# **Integración de Evaluaciones Externas (Fase 1: MVP)**

## **1. Requisitos de la solución**

* **Modelo de Datos Unificado:** Almacenar resultados polimorfos (puntaje, comentarios) sin alterar el esquema de BD.  
* **Capa Anticorrupción (ACL):** Aislar la lógica principal de Buk de las variaciones en las APIs externas.  
* **Gestión Asíncrona:** Procesar operaciones masivas en *background* para evitar *timeouts* en la UI.  
* **Ingesta Segura:** Procesar *webhooks* garantizando **idempotencia** y seguridad Multi-Tenant.  
* **Frontend API:** Exponer *endpoints RESTful* para orquestar las evaluaciones desde la interfaz.

### **Supuestos explícitos**

* **Arquitectura:** Buk opera en Ruby on Rails (RoR) + PostgreSQL. El MVP será **100% nativo** en este stack.  
* **Tráfico:** Operación regular (cientos diarios). Justifica el uso de asincronía nativa sin externalizar cómputo.  
* **Ciclo y Trazabilidad:** TTL de resultados de 6 meses. La conciliación usa estrictamente el id_test_externo.

## **2. Alternativas Arquitectónicas**

| Estrategia | Opción A: Monolito Síncrono | Opción B: Asíncrono Nativo (MVP) | Opción C: Serverless (Fase 2) |
| :---- | :---- | :---- | :---- |
| **Flujo** | API -> Hilo Síncrono -> DB | API -> Sidekiq -> Background -> DB | Gateway -> SQS -> Microservicio -> DB |
| **Estado** | BD Separada (Microservicio) | **BD Compartida (PostgreSQL Buk)** | BD Compartida (PostgreSQL Buk) |

* **Justificación de la Selección (Opción B):** Mantener la base de datos compartida permite realizar reportes de RRHH ultrarrápidos (JOINs nativos). El uso de Sidekiq evita bloquear la UI sin requerir la sobreingeniería de desplegar Kafka o SQS para el tráfico inicial.

## **3. Solución Propuesta**

### **a. Descripción de Flujos**

* **Salida (Frontend a Proveedor):** La API recibe la orden -> Crea registro Pendiente -> Encola SendEvaluationJob vía after_commit -> Retorna 202 Accepted a la UI. El *Worker* traduce el payload y envía el HTTP POST.  
* **Entrada (Webhook a BD):** La API recibe el *webhook* -> Valida HMAC -> Retorna 200 OK -> Encola ProcessWebhookJob. El *Worker* usa *Advisory Locks* para evitar duplicidad, traduce el JSON y actualiza a Completado.

### **b. Diagrama de Arquitectura de Software**
```mermaid
C4Component    
    title Arquitectura Fase 1: Monolito Asíncrono Nativo (Ruby on Rails)

    Container_Boundary(buk_ecosystem, "Ecosistema Buk (Ruby on Rails)") {    
        Container_Boundary(web_layer, "Capa Web / API") {  
            Component(buk_web, "Evaluations Controller", "ActionController", "Expone REST. Responde 202.")    
            Component(webhook_web, "Webhooks Controller", "ActionController", "Valida HMAC y encola.")    
        }  
        Component(job_queue, "Redis In-Memory", "Sidekiq Queue", "Colas de prioridad.")    
        Container_Boundary(worker_layer, "ActiveJob Workers") {  
            Component(outbound_worker, "SendEvaluation", "Ruby", "Traduce y envía POST.")  
            Component(inbound_worker, "ProcessWebhook", "Ruby", "Idempotencia y persiste.")  
        }  
        ComponentDb(buk_db, "Buk Primary DB", "PostgreSQL", "Relacional, JSONB y Locks.")    
    }

    System_Ext(vendor_api, "Proveedores", "APIs")  
    System_Ext(frontend_app, "Frontend App", "React/Vue/Angular")

    Rel(frontend_app, buk_web, "1. POST", "REST")  
    Rel(buk_web, job_queue, "2. Encola (after_commit)", "Redis")    
    Rel(job_queue, outbound_worker, "3. Despacha Job", "Async")    
    Rel(outbound_worker, vendor_api, "4. POST (Adapter)", "HTTPS")    
      
    Rel(vendor_api, webhook_web, "A. Webhook", "HTTPS")    
    Rel(webhook_web, job_queue, "B. Encola", "Redis")    
    Rel(job_queue, inbound_worker, "C. Despacha Job", "Async")  
    Rel(inbound_worker, buk_db, "Valida pg_try_advisory_lock() y escribe JSONB", "SQL")
```
### **c. Diseño del Modelo de Datos (ERD)**
```mermaid
erDiagram    
    %% Entidades Buk Core  
    Postulante ||--o{ Postulacion : "tiene"    
    Seleccion ||--o{ EtapaProceso : "define"    
    EtapaProceso ||--o{ Postulacion : "pertenece"    
        
    %% Entidades Integración  
    Postulacion ||--o{ Evaluacion : "realiza"    
    ProveedorEvaluacion ||--o{ Evaluacion : "provee"    
    Evaluacion ||--|| ResultadoEvaluacion : "genera"

    Evaluacion {    
        UUID id PK    
        UUID postulacion_id FK    
        UUID proveedor_id FK    
        String tenant_id   
        String external_test_id UK   
        String status   
    }  
    ResultadoEvaluacion {    
        UUID id PK    
        UUID evaluacion_id FK    
        String tipo_resultado   
        JSONB metricas   
    }
```
* **Estrategia de Trazabilidad:** La Evaluacion infiere en qué EtapaProceso se encuentra el candidato puenteando a través de la relación histórica de su Postulacion, evitando redundancia de IDs.

### **d. Diagrama de Clases (Patrones ACL)**
```mermaid
classDiagram    
    EvaluationsController --> EvaluationsFacade : Usa  
    WebhooksController --> ProcessWebhookJob : Encola  
    EvaluationsFacade --> SendEvaluationJob : Encola  
    SendEvaluationJob --> IVendorTranslator : Prepara JSON  
    SendEvaluationJob --> IVendorAdapter : Ejecuta HTTP  
    ProcessWebhookJob --> IVendorTranslator : Normaliza JSONB  
      
    class IVendorTranslator {    
        <<interface>>    
        +toVendorFormat(Evaluacion) Hash    
        +toBukFormat(Hash raw) DTO    
    }    
    class IVendorAdapter {  
        <<interface>>  
        +sendRequest(Hash payload) HttpResponse  
    }
```
### **e. Diseño de la API**

**1. Dispara Evaluación (Frontend -> Backend)**

* **POST** ```/api/v1/applications/{postulacion_id}/evaluations```  
* **Body:** 
```JSON
{"id_proveedor": "a1b2", "external_template_id": "tg-101"}
``` 
* **Response:** 202 Accepted -> 
```JSON
{"id_correlacion": "xyz", "status": "PENDING"}
```

**2. Consultar Resultados**

* **GET** ```/api/v1/applications/{postulacion_id}/evaluations?page=1```  
* **Response:** 200 OK -> 
```JSON
{"data": [{"status": "COMPLETED", "resultado": {"metricas": {"Liderazgo": 80}}}]}
```

**3. Ingesta Webhook (Proveedor -> Backend)**

* **POST** ```/webhooks/evaluations/{proveedor_id}```  
* **Headers:** ```X-Proveedor-Signature: {hmac_sha256}```  
* **Body:** 
```JSON 
{"event_id": "evt_999", "payload": {"test_id": "ext_55", "score": 85}}
```  
* **Response:** 200 OK (Encolado) o 401 Unauthorized (HMAC inválido).

### **f. Justificación Tecnológica**

* **Ruby on Rails + Sidekiq:** Rápido *Time-to-Market* sin aprovisionar infraestructura externa.  
* **Postgres Advisory Locks:** Idempotencia nativa a nivel de sesión. Evita duplicidad de *webhooks* sin requerir nodos de Redis exclusivos (los cuales sufren evicción de memoria).  
* **JSONB:** Absorbe polimorfismo de proveedores en una columna, soportando indexado *GIN* para búsquedas.

## **4. Riesgos y Mitigaciones**

1. **Saturación de Cola Background:** *Mitigación:* Crear una cola integrations_queue aislada en Sidekiq para evitar que un pico de pruebas retrase los procesos críticos de Buk.  
2. **Fuga Multi-Tenant:** *Mitigación:* El *Worker* descarta cualquier webhook cuyo tenant_id encriptado no corresponda al dueño legítimo del external_test_id en la BD.  
3. **Mutación de Esquemas de Proveedores:** *Mitigación:* Validación mediante dry-schema en el *Translator* para rechazar JSON malformados antes de intentar persistir en la BD.

## **5. Performance**

* **SLAs de Respuesta:** La API debe responder a la UI (202 Accepted) y a los webhooks (200 OK) en **< 100ms**, delegando el cómputo pesado a Sidekiq.  
* **Gestión de Datos:** *Cron job* para mover registros de ResultadoEvaluacion > 1 año a Cold Storage (S3) para prevenir *bloat* en PostgreSQL.

## **6. Alcance del MVP (MoSCoW) y Tests BDD**

* **Must Have:** Facade/Translator/Adapter en Ruby, Migraciones JSONB, Idempotencia (Advisory Locks), 1 Proveedor.  
* **Should Have:** Rate-Limits limitando a 50 envíos en masa por lote. Dead Letter Queue para webhooks fallidos.  
* **Could/Won't Have:** WebSockets para notificaciones (dependerá de *polling*). No incluirá analíticas complejas ni caducidad automática de pruebas.

**Escenarios Clave (BDD):**

1. **Happy Path:** Se dispara evaluación masiva -> Proveedor envía *webhook* -> Worker normaliza y guarda en BD.  
2. **Idempotencia:** Proveedor reintenta 3 *webhooks* idénticos -> Postgres otorga el *Lock* al primero -> Descarta los otros 2 de forma segura retornando 200 OK.  
3. **Race Condition (Dual-Write):** El registro se encola con after_commit, garantizando que Sidekiq no lo lea antes de que exista en PostgreSQL.
