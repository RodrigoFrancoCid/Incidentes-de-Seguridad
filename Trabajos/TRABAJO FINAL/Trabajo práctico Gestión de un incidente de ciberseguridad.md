# Trabajo práctico: Gestión de un incidente de ciberseguridad

## 1. Descripción del caso

TechNova S.L., empresa dedicada a servicios tecnológicos y con aproximadamente 100 empleados, ha sufrido un incidente de ciberseguridad que podría haber comprometido varios equipos de la organización y afectar a información personal de clientes.

El incidente se inicia cuando varios trabajadores reciben un correo electrónico aparentemente enviado por el departamento de Recursos Humanos. El mensaje solicita revisar una documentación interna y contiene un archivo adjunto que aparenta ser un documento legítimo.

Uno de los empleados descarga y ejecuta el archivo adjunto en su equipo corporativo. Poco después de su ejecución, el departamento de informática comienza a detectar diferentes indicadores de actividad anómala. Entre ellos se encuentran alertas generadas por el antivirus, conexiones de red hacia direcciones IP externas no habituales y actividad sospechosa relacionada con determinados procesos del sistema.

Durante la investigación inicial también se detectan intentos de acceso a carpetas compartidas de la organización. Algunas de estas carpetas contienen documentación interna e información personal de clientes, por lo que existe la posibilidad de que el atacante haya conseguido acceder a dicha información o extraer parte de ella.

La empresa no dispone actualmente de un procedimiento formalizado de prevención y respuesta ante incidentes de ciberseguridad. Tampoco cuenta con un protocolo establecido para la recopilación de evidencias, gestión de incidentes, comunicación interna o actuación ante una posible brecha de datos personales.

Ante esta situación, se constituye un equipo de respuesta al incidente y se designa al responsable de ciberseguridad para coordinar las actuaciones necesarias.

La misión del responsable de ciberseguridad será identificar el origen y alcance del incidente, recopilar y preservar las evidencias, analizar los sistemas y conexiones afectados, contener y eliminar la amenaza, determinar si se ha producido un acceso o extracción de información, recuperar los sistemas afectados y establecer medidas de prevención que reduzcan el riesgo de que el incidente vuelva a producirse.

## 2. Prevención y concienciación

## 2.1. Identificación de los principales riesgos y amenazas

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

## 2.2. Normas de seguridad para los puestos de trabajo

Como responsable del equipo de ciberseguridad de **TechNova S.L.**, se establecen una serie de normas de seguridad destinadas a reducir la probabilidad de que los puestos de trabajo sean utilizados como punto de entrada para ataques informáticos.

Estas medidas están directamente relacionadas con los riesgos identificados en el apartado anterior, especialmente con el phishing, la ejecución de malware, el robo de credenciales y el acceso no autorizado a recursos internos.

### 2.2.1. Uso seguro del correo electrónico

Los empleados deberán aplicar las siguientes medidas al utilizar el correo corporativo:

- No abrir archivos adjuntos procedentes de remitentes desconocidos o sospechosos.
- Comprobar cuidadosamente la dirección real del remitente y no únicamente el nombre mostrado.
- No acceder a enlaces incluidos en correos sospechosos.
- Comprobar el contexto y el contenido del mensaje antes de realizar cualquier acción.
- No proporcionar contraseñas, códigos de verificación ni información confidencial mediante correo electrónico.
- Ante cualquier mensaje sospechoso, deberá utilizarse el procedimiento establecido para comunicarlo al departamento de ciberseguridad.
- Los archivos ejecutables o documentos que soliciten habilitar macros o ejecutar contenido deberán tratarse como potencialmente peligrosos.

En el caso analizado, estas medidas habrían permitido reducir considerablemente la probabilidad de que el empleado ejecutase el archivo malicioso recibido mediante phishing.

---

### 2.2.2. Gestión de contraseñas y autenticación

Los usuarios deberán utilizar contraseñas robustas y diferentes para los distintos servicios corporativos.

Se establecen las siguientes normas:

- No compartir contraseñas con otros trabajadores.
- No almacenar contraseñas en documentos de texto sin protección.
- No utilizar contraseñas relacionadas con información personal fácilmente identificable.
- No reutilizar contraseñas corporativas en servicios personales.
- Utilizar gestores de contraseñas autorizados por la empresa cuando sea necesario.
- Activar autenticación multifactor (MFA) en los servicios que lo permitan.
- Cambiar inmediatamente las credenciales cuando exista sospecha de compromiso.

Estas medidas tienen como objetivo reducir el impacto de un posible robo de credenciales durante un ataque.

---

### 2.2.3. Instalación y ejecución de software

Los empleados no podrán instalar software por iniciativa propia en los equipos corporativos.

Se establecen las siguientes medidas:

- Las aplicaciones deberán proceder de fuentes oficiales y autorizadas.
- La instalación de software deberá ser realizada o autorizada por el departamento de informática.
- No se ejecutarán programas descargados de páginas desconocidas.
- No se utilizarán cracks, activadores ni software de procedencia dudosa.
- Los usuarios no deberán disponer de privilegios administrativos innecesarios.
- Los archivos descargados de Internet deberán analizarse antes de su ejecución cuando exista cualquier duda sobre su procedencia.

Esta medida resulta especialmente importante en el incidente investigado, ya que el ataque se inicia mediante la ejecución de un archivo malicioso.

---

### 2.2.4. Actualizaciones y protección del sistema

Los sistemas operativos y aplicaciones deberán mantenerse actualizados.

La empresa deberá garantizar:

- Actualizaciones de seguridad del sistema operativo.
- Actualización periódica de aplicaciones.
- Antivirus o solución EDR activa.
- Actualización de las bases de datos de detección.
- Firewall activo.
- Desactivación de servicios innecesarios.
- Revisión periódica de software instalado.

Los empleados no deberán desactivar el antivirus, firewall u otros mecanismos de protección establecidos por el departamento de informática.

---

### 2.2.5. Uso de dispositivos externos

El uso de dispositivos USB y otros medios extraíbles deberá estar controlado.

Se establecen las siguientes normas:

- No conectar dispositivos USB desconocidos.
- No utilizar dispositivos encontrados o pertenecientes a terceros.
- Analizar los dispositivos autorizados antes de utilizarlos.
- No ejecutar automáticamente programas contenidos en dispositivos externos.
- Evitar almacenar información corporativa sensible en dispositivos extraíbles sin autorización.
- En caso de pérdida de un dispositivo corporativo, deberá comunicarse inmediatamente al departamento de informática.

---

### 2.2.6. Protección de la información

Los trabajadores deberán aplicar medidas para evitar la exposición accidental o intencionada de información corporativa.

Entre ellas:

- Bloquear el equipo cuando el usuario se ausente de su puesto.
- No dejar documentos confidenciales a la vista.
- No enviar información corporativa a cuentas personales.
- No almacenar información sensible en servicios externos no autorizados.
- Utilizar los recursos compartidos únicamente cuando sean necesarios.
- Respetar los permisos establecidos para cada usuario.
- Eliminar correctamente documentos que contengan información sensible cuando ya no sean necesarios.

La información personal de clientes deberá recibir especial protección debido a las posibles consecuencias legales y de seguridad derivadas de una exposición.

---

### 2.2.7. Uso de recursos compartidos

El acceso a carpetas y recursos compartidos deberá realizarse siguiendo el principio de mínimo privilegio.

Cada trabajador tendrá únicamente los permisos necesarios para desarrollar sus funciones.

Se deberán aplicar las siguientes medidas:

- No compartir carpetas con permisos superiores a los necesarios.
- Revisar periódicamente los permisos.
- Evitar permisos de escritura cuando únicamente sea necesario consultar información.
- Registrar y monitorizar accesos relevantes.
- Revocar inmediatamente los permisos de usuarios que abandonen la empresa o cambien de puesto.
- Separar la información por departamentos cuando sea necesario.

Esta medida es especialmente relevante en el incidente actual, ya que se han detectado intentos de acceso a carpetas compartidas.

---

### 2.2.8. Comunicación de incidentes

Todos los empleados deberán comunicar inmediatamente cualquier comportamiento anómalo.

Algunos ejemplos son:

- Recepción de un correo sospechoso.
- Apertura accidental de un archivo sospechoso.
- Aparición de ventanas inesperadas.
- Antivirus mostrando una alerta.
- Equipo funcionando de manera anormal.
- Archivos que aparecen, desaparecen o cambian de nombre.
- Solicitudes inesperadas de credenciales.
- Conexiones o programas desconocidos.

Los empleados no deberán intentar eliminar por su cuenta posibles evidencias ni modificar el equipo afectado si existe sospecha de un incidente.

En su lugar, deberán informar al departamento de ciberseguridad siguiendo el procedimiento establecido.

---

### 2.2.9. Principio de mínimo privilegio

Los usuarios deberán disponer únicamente de los permisos necesarios para realizar sus funciones.

Los equipos de los empleados no deberán utilizar cuentas con privilegios administrativos de forma habitual.

Cuando sea necesario realizar una tarea administrativa, deberá utilizarse una cuenta autorizada específicamente para ello.

Esta medida permite limitar el impacto de un posible malware, ya que el compromiso de una cuenta con privilegios reducidos dificulta que el atacante pueda realizar determinadas modificaciones en el sistema.

---

### 2.2.10. Monitorización y auditoría

Los equipos corporativos deberán disponer de mecanismos que permitan detectar actividad anómala.

Entre los mecanismos previstos se encuentran:

- Registro de eventos de Windows.
- Antivirus o EDR.
- Firewall.
- Monitorización de conexiones de red.
- Registro de procesos.
- Auditoría de accesos a recursos compartidos.
- Herramientas de monitorización centralizada cuando estén disponibles.

La información obtenida mediante estos mecanismos será fundamental para investigar incidentes como el descrito en este trabajo.

En particular, se realizará seguimiento de procesos considerados relevantes para la investigación, entre ellos `mccc.exe`, analizando su ejecución, ubicación, hash, procesos relacionados y conexiones de red.

---

### 2.2.11. Resumen de las medidas

Las principales medidas de seguridad establecidas para los puestos de trabajo son:

| Área | Medida principal | Riesgo reducido |
|---|---|---|
| Correo | Formación y detección de phishing | Phishing |
| Contraseñas | Contraseñas robustas + MFA | Robo de credenciales |
| Software | Instalación controlada | Malware |
| Actualizaciones | Parches de seguridad | Explotación de vulnerabilidades |
| Antivirus | Protección activa | Malware |
| Firewall | Control de conexiones | Comunicaciones maliciosas |
| USB | Control de dispositivos externos | Malware |
| Recursos compartidos | Mínimo privilegio | Acceso no autorizado |
| Información | Protección de datos sensibles | Exfiltración |
| Monitorización | Logs y seguimiento de procesos | Detección tardía |
| Incidentes | Comunicación inmediata | Propagación y pérdida de evidencias |

Estas normas permiten establecer una primera línea de defensa frente al incidente analizado. Sin embargo, las medidas técnicas deben complementarse con la **formación y concienciación de los empleados**, ya que el factor humano constituye uno de los principales elementos implicados en los ataques de phishing.

## 2.3. — Plan de formación y concienciación

El objetivo del plan de formación es conseguir que los empleados de TechNova S.L. sepan identificar situaciones de riesgo y conozcan cómo actuar ante ellas. No se busca que los trabajadores sean expertos en ciberseguridad, sino que sean capaces de reconocer las amenazas más habituales y evitar errores que puedan facilitar un incidente.

## Plan de formación

La formación se realizará de forma sencilla y práctica, dividida en varias sesiones:

| Sesión | Contenido |
|---|---|
| 1. Phishing | Cómo reconocer correos falsos, enlaces sospechosos y archivos adjuntos peligrosos. |
| 2. Contraseñas y cuentas | Uso de contraseñas seguras, MFA y riesgos de compartir credenciales. |
| 3. Archivos y programas | Riesgos de ejecutar programas desconocidos o descargar software de fuentes no fiables. |
| 4. Información y recursos compartidos | Protección de documentos, carpetas compartidas y datos personales de clientes. |
| 5. Qué hacer ante un incidente | Cómo comunicar rápidamente un correo, archivo o comportamiento sospechoso al equipo de informática. |

Las sesiones serán breves y acompañadas de ejemplos reales para que los trabajadores puedan identificar situaciones similares en su trabajo diario.

## Concienciación mediante una simulación

Como actividad de concienciación, se puede realizar una **simulación controlada de phishing**. Los empleados recibirían un correo de prueba que imite una situación habitual de la empresa, por ejemplo, un supuesto mensaje de Recursos Humanos solicitando revisar un documento.

La simulación permitiría comprobar cuántos empleados:

- Abren el correo.
- Pulsan sobre el enlace o intentan abrir el archivo.
- Introducen sus credenciales.
- Detectan que se trata de una simulación y la comunican al departamento correspondiente.

La finalidad no sería castigar a los trabajadores, sino utilizar el resultado para mostrarles **qué podría haber ocurrido en un caso real**.

Por ejemplo, después de la simulación se podría mostrar de forma controlada el recorrido de un ataque:

**Correo falso → empleado abre el archivo → malware se ejecuta → el atacante obtiene acceso al equipo → intenta acceder a otros recursos → puede llegar a información de la empresa o de clientes.**

De esta forma, los empleados pueden comprender que un simple clic puede convertirse en un problema de seguridad mucho mayor.

## Ejemplo de actividad de concienciación

También se puede realizar una pequeña demostración durante la formación. En un entorno de laboratorio aislado, se puede enseñar cómo un archivo aparentemente inofensivo puede provocar diferentes acciones cuando se ejecuta.

La demostración debe realizarse únicamente sobre máquinas de prueba y sin utilizar información real de la empresa.

El objetivo es que los empleados entiendan una idea sencilla:

> **La seguridad de la empresa no depende únicamente del antivirus o del departamento de informática. Un error de un usuario puede ser el primer paso de un incidente de mayor gravedad.**

Finalmente, se recordará a los trabajadores que **informar rápidamente de un error también es una medida de seguridad**. Si un empleado abre por accidente un archivo sospechoso, debe comunicarlo inmediatamente y no intentar borrar las evidencias ni ocultar lo ocurrido.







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
