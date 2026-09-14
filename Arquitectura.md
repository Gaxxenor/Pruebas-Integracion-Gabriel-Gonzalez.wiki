PASO 18 — Arquitectura

### Flujo de Solicitud (Inbound)
HTTP
 ↓
delivery
 ↓
application
 ↓
domain

### Flujo de Persistencia (Outbound)
application
 ↓
port
 ↓
infrastructure
 ↓
database

### Componentes y Responsabilidades
* **delivery:** recibe HTTP.
* **application:** reglas/caso de uso.
* **domain:** modelos.
* **infrastructure:** persistencia.
* **port:** desacoplamiento.