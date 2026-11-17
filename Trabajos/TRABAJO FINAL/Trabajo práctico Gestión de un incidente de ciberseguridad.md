# Trabajo práctico: Gestión de un incidente de ciberseguridad

## 1. Descripción del caso

TechNova S.L., empresa dedicada a servicios tecnológicos y con aproximadamente 100 empleados, ha sufrido un incidente de ciberseguridad que podría haber comprometido varios equipos de la organización y afectar a información personal de clientes.

El incidente se inicia cuando varios trabajadores reciben un correo electrónico aparentemente enviado por el departamento de Recursos Humanos. El mensaje solicita revisar una documentación interna y contiene un archivo adjunto que aparenta ser un documento legítimo.

Uno de los empleados descarga y ejecuta el archivo adjunto en su equipo corporativo. Poco después de su ejecución, el departamento de informática comienza a detectar diferentes indicadores de actividad anómala. Entre ellos se encuentran alertas generadas por el antivirus, conexiones de red hacia direcciones IP externas no habituales y actividad sospechosa relacionada con determinados procesos del sistema.

Durante la investigación inicial también se detectan intentos de acceso a carpetas compartidas de la organización. Algunas de estas carpetas contienen documentación interna e información personal de clientes, por lo que existe la posibilidad de que el atacante haya conseguido acceder a dicha información o extraer parte de ella.

La empresa no dispone actualmente de un procedimiento formalizado de prevención y respuesta ante incidentes de ciberseguridad. Tampoco cuenta con un protocolo establecido para la recopilación de evidencias, gestión de incidentes, comunicación interna o actuación ante una posible brecha de datos personales.

Ante esta situación, se constituye un equipo de respuesta al incidente y se designa al responsable de ciberseguridad para coordinar las actuaciones necesarias.

La misión del responsable de ciberseguridad será identificar el origen y alcance del incidente, recopilar y preservar las evidencias, analizar los sistemas y conexiones afectados, contener y eliminar la amenaza, determinar si se ha producido un acceso o extracción de información, recuperar los sistemas afectados y establecer medidas de prevención que reduzcan el riesgo de que el incidente vuelva a producirse.

## 2. Actividades

# 1. Prevención y concienciación

## 1.1. Identificación de los principales riesgos y amenazas

Como responsable del equipo de ciberseguridad de **TechNova S.L.**, antes de establecer las medidas de prevención considero necesario identificar los principales riesgos a los que está expuesta la organización.

El incidente analizado tiene como punto de entrada un **correo de phishing**, pero el riesgo no se limita al propio correo. Una vez que el empleado ejecuta el archivo malicioso, pueden producirse diferentes consecuencias: compromiso del equipo, robo de credenciales, acceso a recursos compartidos, comunicación con servidores externos y posible exposición de información personal.

Los principales riesgos identificados son los siguientes:

| ID | Riesgo / amenaza | Descripción | Posible consecuencia |
|---|---|---|---|
| R1 | **Phishing** | Correos fraudulentos que imitan comunicaciones legítimas de la empresa para engañar a los empleados. | Ejecución de malware, robo de credenciales o acceso inicial a la red. |
| R2 | **Ingeniería social** | Manipulación de los empleados para conseguir que realicen acciones inseguras. | Entrega de información, apertura de archivos o acceso no autorizado. |
| R3 | **Malware** | Ejecución de software malicioso mediante archivos adjuntos o enlaces. | Compromiso del equipo, robo de información y comunicaciones con servidores externos. |
| R4 | **Compromiso de credenciales** | Obtención o utilización ilegítima de las credenciales de un empleado. | Acceso a sistemas, cuentas y carpetas compartidas. |
| R5 | **Acceso no autorizado a recursos compartidos** | Utilización de un equipo comprometido para intentar acceder a carpetas o recursos de otros sistemas. | Acceso, modificación o extracción de información. |
| R6 | **Exfiltración de información** | Extracción de documentos o datos desde los sistemas de la empresa hacia un sistema externo. | Pérdida de confidencialidad y posible brecha de datos personales. |
| R7 | **Conexiones maliciosas** | Comunicación de equipos comprometidos con direcciones IP o dominios externos sospechosos. | Control remoto, descarga de malware o envío de información. |
| R8 | **Falta de monitorización** | Ausencia de mecanismos suficientes para detectar y analizar actividad anómala. | Mayor tiempo de permanencia del atacante y dificultad para investigar el incidente. |
| R9 | **Falta de procedimientos de respuesta** | La empresa no dispone de un protocolo formal para gestionar incidentes. | Respuesta desorganizada, pérdida de evidencias y mayor impacto. |
| R10 | **Falta de formación del personal** | Los empleados pueden desconocer cómo identificar y comunicar amenazas. | Mayor probabilidad de éxito de ataques de phishing e ingeniería social. |

### Priorización de los riesgos

No todos los riesgos tienen la misma importancia. En este incidente considero prioritarios aquellos que pueden provocar directamente la entrada del atacante o facilitar su permanencia dentro de la organización.

#### Riesgos críticos/prioritarios

- **R1 — Phishing**
- **R3 — Malware**
- **R4 — Compromiso de credenciales**
- **R5 — Acceso no autorizado a recursos compartidos**
- **R6 — Exfiltración de información**

#### Riesgos importantes

- **R7 — Conexiones maliciosas**
- **R8 — Falta de monitorización**
- **R9 — Falta de procedimientos**
- **R10 — Falta de formación**

El **phishing** se considera el riesgo inicial más relevante en el escenario planteado, ya que constituye el mecanismo utilizado para conseguir que un empleado ejecute el archivo malicioso. Sin embargo, la gravedad del incidente aumenta debido a los riesgos posteriores relacionados con el compromiso del equipo, el acceso a recursos internos y la posible extracción de información.

### Relación entre los riesgos

En este caso los riesgos no se producen de forma aislada, sino que forman una cadena:

```text
Phishing
   ↓
Ingeniería social
   ↓
Ejecución del malware
   ↓
Compromiso del equipo
   ↓
Posible robo de credenciales
   ↓
Acceso a recursos compartidos
   ↓
Comunicación con sistemas externos
   ↓
Posible extracción de información
```

Esta relación será importante durante el resto del trabajo, ya que las medidas de prevención y las técnicas de detección deberán intentar **romper esta cadena en diferentes puntos**.



### 1. Prevención y concienciación

- Identificar los principales riesgos y amenazas.
- Establecer normas de seguridad para los puestos de trabajo.
- Diseñar un plan de formación y concienciación para los empleados.
- Crear un cartel sobre phishing y una guía de buenas prácticas.
- Explicar la utilidad del cifrado simétrico y asimétrico, las funciones hash, los certificados digitales, las firmas electrónicas, las PKI y Diffie-Hellman.

### 2. Detección y auditoría (auditar el seguimiento de procesos(mccc.exe))

- Clasificar el incidente y determinar su gravedad.
- Identificar qué sistemas y servicios pueden estar afectados.
- Indicar qué herramientas utilizarías para detectar y monitorizar la amenaza.
- Explicar qué registros consultarías (antivirus, firewall, sistema operativo y tráfico de red).
- Investigar las direcciones IP y dominios sospechosos mediante técnicas OSINT.
- Elaborar una ficha de registro del incidente.

### 3. Investigación y análisis

- Identificar las evidencias que sería necesario recopilar.
- Explicar cómo preservarías su integridad.
- Investigar el correo electrónico y el archivo malicioso.
- Analizar las conexiones sospechosas.
- Explicar cómo documentarías la cadena de custodia.
- Calcular el hash SHA-256 de un archivo y explicar su utilidad.

### 4. Respuesta y recuperación

Diseñar un procedimiento de actuación que contemple:

- Aislamiento de los equipos afectados.
- Bloqueo de conexiones maliciosas.
- Revocación de credenciales comprometidas.
- Eliminación de la amenaza.
- Recuperación de los sistemas y servicios.
- Medidas para evitar nuevos incidentes.

Explicar cómo aplicarías los principios de anticipación, resistencia, recuperación y evolución de la ciberresiliencia.

### 5. Notificación y organismos de respuesta

- Elaborar un modelo de comunicación interna del incidente.
- Explicar cuándo sería necesario notificar una brecha de datos personales a la AEPD.
- Identificar los organismos CERT/CSIRT y describir sus funciones.
- Investigar al menos dos equipos de respuesta nacionales o internacionales a los que podría recurrir la empresa.

### 6. Simulación

Preparar una breve simulación de una reunión del equipo de respuesta ante incidentes.

Durante la simulación se introducirán nuevas circunstancias:

- Se descubre otro equipo infectado.
- Aparecen indicios de extracción de información.
- El atacante mantiene acceso a la infraestructura.
- La dirección solicita recuperar los servicios inmediatamente.

El grupo deberá justificar sus decisiones y explicar cómo actuaría ante cada situación.

## 3. Entrega

Se entregará un documento técnico en formato PDF que incluya:

- Portada e índice.
- Desarrollo de los seis apartados.
- Capturas de pantalla de las pruebas prácticas.
- Herramientas utilizadas y resultados obtenidos.
- Conclusiones y fuentes consultadas.

## 4. Evaluación

| Criterio | Porcentaje |
|---|---:|
| Prevención y concienciación | 15 % |
| Detección y auditoría | 20 % |
| Investigación y análisis | 20 % |
| Respuesta y recuperación | 20 % |
| Notificación y CERT/CSIRT | 15 % |
| Simulación y defensa | 10 % |
| **Total** | **100 %** |

## 5. Condiciones

- Trabajo individual.
- Se valorará la aplicación práctica de los conocimientos y el uso de herramientas reales.
- Las pruebas se realizarán exclusivamente en equipos y entornos autorizados.
- En Github.

**Objetivo:** demostrar que sabes prevenir, detectar, investigar, gestionar y documentar un incidente de ciberseguridad, desde su identificación inicial hasta la recuperación de los sistemas.
