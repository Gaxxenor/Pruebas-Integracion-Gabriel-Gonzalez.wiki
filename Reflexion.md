Las pruebas más complejas fueron las de integración y sistema debido a que involucran múltiples componentes y requieren controlar el estado de la base de datos. H2 permitió ejecutar pruebas rápidas y aisladas, mientras que Testcontainers permitió comprobar el comportamiento contra un PostgreSQL real y detectar diferencias de dialecto SQL.

Mockito resultó útil para aislar la lógica de negocio y simular errores de infraestructura que serían difíciles de provocar con una base de datos real. Sin embargo, los mocks no permiten comprobar que las consultas SQL y la persistencia real funcionen correctamente.

Las pruebas HTTP permitieron validar el sistema desde la perspectiva de un cliente externo, mientras que Pact permitió verificar que el contrato entre consumidor y proveedor se mantuviera.

JaCoCo permitió identificar qué partes del código estaban realmente cubiertas y mostró la importancia de combinar pruebas unitarias, de integración y de sistema.

Como mejora futura, el proyecto podría utilizar un Pact Broker y automatizar completamente la ejecución de las pruebas mediante GitHub Actions.