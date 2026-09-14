| Tipo | Qué prueba | Herramienta |
| :--- | :--- | :--- |
| **Unitaria** | Lógica aislada | JUnit + Mockito |
| **Integración** | Registry + BD | JUnit + H2 |
| **Integración real** | Registry + PostgreSQL | Testcontainers |
| **Sistema** | Aplicación completa vía HTTP | Spring Boot + TestRestTemplate |
| **Contrato** | Acuerdo consumidor/proveedor | Pact |