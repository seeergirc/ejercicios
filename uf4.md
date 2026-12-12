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