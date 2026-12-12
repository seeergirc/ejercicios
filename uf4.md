# **T04 — Ejercicios de clase**

## **EC4.1 ¿IaaS, PaaS o SaaS?**

| # | Servicio                          | IaaS | PaaS | SaaS |
|---|-----------------------------------|------|------|------|
| 1. | Amazon EC2                     | X |  |  |
| 2. | Google Workspace (Gmail, Docs) |  |  | X |
| 3. | Heroku (desplegar una web)     |  | X |   |
| 4. | GitHub                         |  |  | X |
| 5. | Salesforce                     |  |  | X |
| 6. | Azure Virtual Machines         | X |  |  |
| 7. | Microsoft 365                  |  |  | X |
| 8. | Google App Engine              |  | X |  |

## **EC4.2 Modelos de despliegue**

**Diferencias entre los modelos:**

- **Cloud pública:** servicios ofrecidos por un proveedor a través de Internet y compartidos entre diferentes clientes.
- **Cloud privada:** infraestructura utilizada exclusivamente por una organización.
- **Cloud híbrida:** combinación de cloud pública y privada que permite trabajar conjuntamente.
- **Cloud comunitaria:** infraestructura compartida por varias organizaciones con necesidades o requisitos comunes.
- **Multi-cloud:** utilización de servicios de varios proveedores de cloud diferentes.

**Clasificación de los escenarios:**

| Escenario | Modelo |
|-----------|--------|
| Una pyme TIC de 10 personas contrata Google Workspace. | Cloud pública |
| Una consultoría IT aloja una aplicación en AWS para un cliente bancario europeo que obliga a mantener todos los datos en la UE. | Cloud pública     |
| Varios hospitales públicos catalanes comparten una plataforma de gestión de pruebas médicas. | Cloud comunitaria |
| Una empresa de SaaS distribuye su servicio entre AWS y Azure para evitar depender de un único proveedor. | Multi-cloud |

## **EC4.3 ¿Qué gestiona el cliente?**

| Nivel | Qué gestiona el cliente | Qué gestiona el proveedor |
|-------|-------------------------|---------------------------|
| IaaS | Sistema operativo, aplicaciones, datos y configuraciones. | Servidores físicos, almacenamiento, red y virtualización. |
| PaaS | Aplicaciones y datos. | Servidores, sistema operativo, redes, almacenamiento y entorno de ejecución. |
| SaaS | Configuración del servicio y sus propios datos. | Aplicación, sistema operativo, servidores, almacenamiento y mantenimiento. |

## **EC4.4 Funciones principales de la cloud**

| Función | Ejemplo |
|---------|---------|
| 1. Procesamiento de datos | AWS Lambda |
| 2. Intercambio de información | CloudFront CDN |
| 3. Ejecución de aplicaciones | Amazon EC2 |
| 4. Almacenamiento | Amazon S3 |

## **EC4.5 ¿Edge o cloud?**

| Escenario  | Edge | Cloud | Justificación |
|------------|------|-------|---------------|
| 1. Un coche autónomo detecta un peligro inminente y debe frenar. | X |  | Necesita reaccionar inmediatamente sin depender de Internet. |
| 2. Una web de comercio electrónico recomienda productos basándose en el historial del cliente. |  | X | Necesita procesar grandes cantidades de datos de los usuarios. |
| 3. Gafas AR que quieren reconocer objetos en menos de 50 ms. | X |  | Necesitan una respuesta muy rápida y con poca latencia. |
| 4. Entrenamiento mensual de un modelo de IA con datos de los últimos 30 días. |  | X | Necesita mucha capacidad de procesamiento y almacenamiento.                      |
| 5. Sensor de una fábrica que debe filtrar lecturas normales y solo enviar alarmas. | X |  | Puede filtrar los datos localmente y enviar solamente la información importante. |
| 6. Un dispositivo médico que debe seguir funcionando aunque la red caiga. | X |  | Debe poder funcionar localmente sin depender de una conexión a Internet. |