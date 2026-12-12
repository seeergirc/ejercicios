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

## **EC4.6 Cloud vs. Edge vs. Fog vs. Mist**

Lee la afirmación siguiente y responde:

>"Edge, fog y mist no compiten con la cloud, sino que colaboran con ella: cada nivel se encarga de una parte del procesamiento según la latencia, el ancho de banda y la privacidad requeridas."

Completa esta tabla poniendo cada actividad en el nivel correcto (cloud, edge, fog, mist) y justificando brevemente:

| Actividad  | Nivel | Justificación |
|------------|-------|---------------|
| Control de un brazo robótico en tiempo real (ms). | Edge | Necesita procesar las órdenes cerca del dispositivo para reducir la latencia. |
| Agregación de datos de 50 sensores de una nave industrial cada segundo. | Fog | Una pasarela local puede reunir y procesar los datos de varios sensores. |
| Cálculo mensual de KPIs de producción de toda la planta. | Cloud | Permite almacenar y analizar grandes cantidades de datos históricos. |
| Filtrado de una lectura de temperatura dentro del propio sensor. | Mist | El procesamiento se realiza directamente en el sensor. |
| Entrenamiento de un modelo de IA con 1 año de datos. | Cloud | Necesita una gran capacidad de almacenamiento y procesamiento. |
| Pasarela entre dispositivos dentro de un clúster de dispositivos IoT. | Fog | Coordina y gestiona la comunicación entre varios dispositivos cercanos. |

## **EC4.7 Ventajas de la cloud en sistemas conectados**

> La empresa IoT Broker SL gestiona 100.000 sensores distribuidos por toda Europa. Al migrar su plataforma a una cloud pública puede obtener estas ventajas:

1. **Escalabilidad:** puede aumentar o reducir los recursos según la cantidad de sensores conectados.
2. **Elasticidad:** permite responder automáticamente a los picos repentinos de datos cuando miles de sensores envían información al mismo tiempo.
3. **Ahorro económico:** no necesita comprar y mantener servidores físicos propios. Paga por los recursos que utiliza.
4. **Disponibilidad:** puede distribuir sus servicios en diferentes centros de datos para reducir el riesgo de interrupciones.
5. **Acceso desde cualquier lugar:** permite consultar y gestionar los datos de los sensores desde diferentes ubicaciones de Europa mediante Internet.

## **EC4.8 Arquitectura híbrida para una consultora IT**

>Una consultora IT de 80 personas quiere montar una plataforma de monitorización remota para clientes industriales con requisitos variados (algunos quieren datos en la UE, otros no; algunos requieren latencia muy baja, otros no).

Para ello, utilizaría una arquitectura híbrida que combine Edge, Fog, Cloud pública y Cloud privada.

### **1. ¿Dónde va cada componente?**

- **Edge:** se instala en los sensores y máquinas industriales de cada cliente. Procesa los datos que necesitan respuestas inmediatas.
- **Fog:** se instala en pasarelas o servidores locales de cada fábrica. Recoge los datos de varios dispositivos, los agrupa y filtra.
- **Cloud pública:** se utiliza para clientes que no tienen requisitos especiales de privacidad o ubicación. También permite escalar los recursos cuando aumenta el volumen de datos.
- **Cloud privada:** se utiliza para clientes que necesitan mayor control sobre sus datos o requisitos específicos de seguridad y residencia. Puede alojarse en infraestructura ubicada en la UE.

### **2. ¿Qué datos viajan entre capas?**

- **Edge -> Fog:** lecturas de sensores, alertas y datos procesados localmente.
- **Fog -> Cloud:** datos agrupados, estadísticas y eventos importantes.
- **Cloud -> Fog -> Edge:** configuraciones, actualizaciones y órdenes de monitorización.
- **Cloud pública <-> Cloud privada:** únicamente información autorizada y necesaria para los servicios compartidos.

### **3. ¿Qué ventajas obtenemos de la combinación?**

- **Menor latencia:** Edge permite responder rápidamente a los eventos importantes.
- **Mayor seguridad:** los datos sensibles pueden permanecer en la infraestructura privada.
- **Flexibilidad:** cada cliente puede utilizar la infraestructura que mejor se adapte a sus necesidades.
- **Escalabilidad:** la cloud pública permite aumentar los recursos cuando hay muchos dispositivos conectados.
- **Menor tráfico de red:** Fog y Edge filtran y agrupan los datos antes de enviarlos a la cloud.

### **4. ¿Qué riesgo principal vemos y cómo lo mitigamos?**

El principal riesgo es la **seguridad y privacidad de los datos**, ya que la información de diferentes clientes circula entre varias capas y plataformas.

Para mitigarlo:

- Cifrar los datos durante su transmisión y almacenamiento.
- Separar los datos de cada cliente.
- Aplicar permisos de acceso según el usuario.
- Mantener los datos de los clientes europeos en centros de datos de la UE cuando sea obligatorio.
- Realizar copias de seguridad periódicas.

### **Diagrama de la arquitectura**

```text
   SENSORES Y MÁQUINAS INDUSTRIALES     
                   │                    
                   ▼                    
           ┌─────────────────┐          
           │    EDGE         │          
           │ Procesamiento   │          
           │ en tiempo real  │          
           │                 │          
           └───────┬─────────┘          
                   ▼                    
           ┌─────────────────┐          
           │     FOG         │          
           │ Agrupa y filtra|│          
           │ datos locales   │          
           └───────┬─────────┘          
                   │                    
                   ▼                    
          ┌────────────────┐            
          │TIPO DE CLIENTE │            
          └────────────────┘            
         ┌───────      ──────┐          
         │                   │          
         ▼                   ▼          
 ┌───────────────┐   ┌─────────────────┐
 │ CLOUD PUBLICA │   │ CLOUD PRIVADA   │
 │ Clientes sin  │   │ Datos sensibles │
 │ requisitos    │   │ y datos en UE   │
 │ especiales    │   │                 │
 └───────────────┘   └─────────────────┘
        ────┐         ┌────────         
            │         │                 
            ▼         ▼                 
      ┌──────────────────┐              
      │  PLATAFORMA DE   │              
      │  MONITORIZACION  │              
      └────────┬─────────┘              
               │                        
               │                        
      ┌────────┴──────────────┐         
      ▼                       ▼         
┌───────────┐         ┌──────────────┐  
│ DASHBOARD │         │ INFORMES Y   │  
│ CLIENTES  │         │ ESTADISTICAS │  
└───────────┘         └──────────────┘  
```