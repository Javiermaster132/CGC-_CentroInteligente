# Centro Inteligente — laboratorio eléctrico

Repositorio de ingeniería para la evolución del piloto IRO hacia un centro de inteligencia operativa asistido por un gemelo digital.

**Estado:** base de migración. El código completo, el modelo eléctrico y la configuración del piloto no están publicados todavía. Este repositorio es público; la importación de material de cliente debe realizarse en un repositorio privado y con autorización de distribución.

## Contrato de integración del laboratorio

- HMI local: `http://127.0.0.1:18188/`.
- Outstation DNP3 TCP local: puerto `20000`, únicamente lectura desde el master.
- El frontend modifica un escenario sintético en Java; el outstation publica las BI y AI asignadas sin cambiar sus índices, tipos ni unidades.
- ETAP es el motor de análisis eléctrico previsto. La simulación de laboratorio no equivale a una corrida ETAP ni permite maniobras físicas.

## Importación

Antes de incorporar los fuentes completos, cambiar la visibilidad a privada en Settings > General > Danger Zone > Change repository visibility. Revisar permisos y autorización para los datos y símbolos de terceros. No publicar el XML, topología, catálogo de activos, mapa de puntos, capturas, credenciales ni binarios de terceros en un repositorio público.

El paquete original v0.7 sigue siendo la referencia de la migración. No se han realizado despliegues ni conexiones a infraestructura productiva.
