# Trabajo práctico: Gestión de un incidente de ciberseguridad

## Descripción del caso

Varios empleados reciben un correo electrónico aparentemente procedente del departamento de Recursos Humanos. El mensaje contiene un documento adjunto que solicita ser revisado.

Uno de los empleados abre el documento y ejecuta el contenido que contiene. Poco después comienzan a detectarse comportamientos anómalos en su equipo, incluyendo actividad de procesos desconocidos y conexiones de red hacia sistemas externos.

El equipo de informática también detecta intentos de acceso a recursos compartidos de la organización. Algunas de estas ubicaciones contienen información interna y datos personales de clientes.

En este momento se desconoce el alcance real del incidente, por lo que se inicia una investigación para determinar cómo se produjo la infección, qué sistemas han sido afectados, qué actividad ha realizado el atacante y si se ha producido acceso o extracción de información.
# 1. Prevención y concienciación

Antes de investigar el incidente, TechNova S.L. debe establecer unas medidas básicas para reducir la probabilidad de que vuelva a producirse. En este apartado se identifican los principales riesgos y se establecen unas normas sencillas para los trabajadores.

## 1.1. Identificación de riesgos y amenazas

Los principales riesgos relacionados con el incidente son:

| Riesgo | Descripción | Consecuencia |
|---|---|---|
| Phishing | Correos que imitan comunicaciones legítimas. | Robo de credenciales o infección. |
| Malware | Ejecución de archivos maliciosos. | Compromiso del equipo. |
| Robo de credenciales | Obtención de usuarios y contraseñas. | Acceso no autorizado. |
| Acceso a recursos compartidos | Uso de un equipo comprometido para acceder a carpetas internas. | Acceso o robo de información. |
| Exfiltración | Envío de información hacia sistemas externos. | Pérdida de confidencialidad. |
| Conexiones maliciosas | Comunicación con IPs o dominios sospechosos. | Control remoto o transferencia de información. |
| Error humano | Falta de conocimientos o incumplimiento de las normas. | Facilita el éxito del ataque. |

---

## 1.2. Normas de seguridad para los puestos de trabajo

Los trabajadores de TechNova deberán cumplir unas normas básicas:

- No abrir archivos adjuntos sospechosos ni pulsar enlaces desconocidos.
- Comprobar el remitente antes de responder a un correo.
- No introducir credenciales en páginas no verificadas.
- Utilizar contraseñas seguras y diferentes.
- Activar la autenticación multifactor cuando esté disponible.
- No instalar programas sin autorización.
- Mantener actualizado el sistema y el antivirus.
- No conectar dispositivos USB desconocidos.
- Bloquear el equipo cuando el puesto quede desatendido.
- No compartir contraseñas ni cuentas.
- Utilizar únicamente los recursos compartidos necesarios para el trabajo.
- Comunicar inmediatamente cualquier comportamiento extraño o posible incidente.

Una norma especialmente importante será:

> **Ante la duda, no interactuar con el archivo o enlace y comunicarlo al departamento de informática.**

---

## 1.3. Plan de formación y concienciación

La formación será breve y práctica, centrada principalmente en los riesgos que han provocado el incidente.

| Formación | Contenido |
|---|---|
| Phishing | Identificar correos y archivos sospechosos. |
| Contraseñas | Uso correcto de contraseñas y MFA. |
| Malware | Riesgos de ejecutar archivos desconocidos. |
| Información | Protección de documentos y recursos compartidos. |
| Incidentes | Cómo y cuándo comunicar un problema. |

Como actividad de concienciación se realizará una **simulación controlada de phishing**. Se enviará un correo ficticio similar a uno que podría recibir un empleado y se comprobará si los trabajadores detectan el engaño.

Después de la simulación se mostrará cómo un simple error puede iniciar una cadena de ataque:

**Abrir archivo → ejecutar malware → comprometer el equipo → acceder a recursos → posible robo de información.**

## 1.4. Material de concienciación

---

Se elaborará un pequeño cartel para colocar en los puestos de trabajo con las principales recomendaciones:

### ⚠️ ANTES DE HACER CLIC, PIENSA

**¿Conozco al remitente?**  
**¿Esperaba este archivo?**  
**¿El enlace parece legítimo?**  
**¿Me están pidiendo una contraseña o información sensible?**

Si algo no encaja:

**NO HAGAS CLIC → NO ABRAS EL ARCHIVO → AVISA A INFORMÁTICA**

### Recuerda

- Un correo puede parecer completamente legítimo y ser falso.
- Un archivo aparentemente normal puede contener malware.
- Nunca compartas tus credenciales.
- Informar rápidamente de un error puede evitar que un incidente empeore.

<img width="447" height="698" alt="cartel phising" src="https://github.com/user-attachments/assets/e090ce48-7dc7-4f52-ad5c-956c6a0bb5e9" />


---

## 1.5. Explicación de conceptos de criptografía

Para entender estos conceptos podemos relacionarlos con situaciones sencillas de la vida cotidiana:

| Concepto | ¿Para qué sirve? | Ejemplo cotidiano |
|---|---|---|
| 🟦 **Cifrado simétrico** | 🔐 Protege información utilizando **la misma clave para cifrar y descifrar**. | 🗝️ **Una caja con una llave:** la misma llave sirve para cerrar y abrir la caja. |
| 🟪 **Cifrado asimétrico** | 🔑 Utiliza **dos claves diferentes**: una pública y otra privada. | 📬 **Un buzón:** cualquiera puede introducir una carta, pero solo el dueño tiene la llave para abrirlo. |
| #️⃣ **Hash** | 🛡️ Comprueba que un archivo **no ha sido modificado**. | 👆 **Una huella dactilar:** permite identificar algo mediante una "huella" única. |
| 📜 **Certificado digital** | ✅ Verifica la **identidad** de una persona, empresa o página web. | 🪪 **Un DNI:** permite comprobar que una persona es realmente quien dice ser. |
| ✍️ **Firma electrónica** | 🖊️ Permite verificar **quién firma** y la **integridad del documento**. | 📝 **Firmar un contrato:** demuestra quién lo ha firmado y permite comprobar si ha sido alterado. |
| 🏛️ **PKI** | 🔐 Gestiona **certificados digitales, claves y relaciones de confianza**. | 🏢 **Una oficina que valida documentos:** se encarga de comprobar que los documentos y acreditaciones son válidos. |
| 🔄 **Diffie-Hellman** | 🤝 Permite establecer una **clave secreta compartida** a través de una comunicación que puede ser observada. | 🤫 **Dos personas acuerdan una contraseña sin decirla en voz alta:** ambas terminan con la misma clave sin transmitirla directamente. |

---

# 2. Detección y auditoría

Una vez establecidas las medidas de prevención, el siguiente paso es detectar posibles actividades sospechosas y comprobar qué ha ocurrido en los sistemas afectados.

## 2.1. Clasificación y gravedad del incidente

El incidente de TechNova se clasifica como un **incidente de seguridad de alta gravedad**, ya que existe la posibilidad de que un equipo haya sido comprometido y que el atacante haya conseguido acceder a recursos internos y a información personal.

La gravedad podrá modificarse durante la investigación dependiendo de las evidencias encontradas.

## 2.2. Sistemas y servicios afectados

Inicialmente se consideran potencialmente afectados:

- 💻 Equipos Windows de los empleados.
- 🖥️ Servidores internos.
- 📁 Carpetas y recursos compartidos.
- 🌐 Comunicaciones de red.
- 👤 Cuentas y credenciales de usuarios.

No se dará por confirmado que todos estos sistemas estén comprometidos. **La investigación práctica deberá determinar cuáles han sido realmente afectados.**

## 2.3. Herramientas de detección y monitorización

Para investigar el incidente se utilizarán herramientas que permitan observar los sistemas, procesos, archivos y comunicaciones.

| Área             | Herramientas                        |
| ---------------- | ----------------------------------- |
| 💻 Sistema       | Visor de eventos, PowerShell, CMD   |
| ⚙️ Procesos      | Administrador de tareas, PowerShell |
| 🌐 Red           | `netstat`, Wireshark                |
| 🛡️ Seguridad    | Antivirus / Windows Defender        |
| 📁 Archivos      | Explorador, PowerShell, hashes      |
| 🔎 Investigación | Herramientas OSINT                  |

Estas herramientas permitirán obtener evidencias que posteriormente serán analizadas.

## 2.4. Logs y evidencias

Durante la investigación se revisarán principalmente:

- Logs del antivirus.
- Eventos de Windows.
- Conexiones de red.
- Procesos ejecutándose.
- Archivos creados o modificados.
- Accesos a recursos compartidos.
- Actividad de las cuentas de usuario.

El objetivo será establecer **qué ocurrió, cuándo ocurrió y qué sistemas estuvieron involucrados**.

## 2.5. OSINT

Cuando se obtengan direcciones IP, dominios u otros indicadores sospechosos, se podrá utilizar información pública para comprobar si han sido relacionados anteriormente con actividades maliciosas.

La información obtenida mediante OSINT se utilizará como **indicio**, no como prueba definitiva de que un sistema sea malicioso.

## 2.6. Registro del incidente

Toda la información relevante se irá registrando en una ficha de incidente:

| Campo            | Información                                      |
| ---------------- | ------------------------------------------------ |
| ID               | Identificador del incidente                      |
| Fecha/hora       | Momento de detección                             |
| Sistema afectado | Equipo o servicio                                |
| Descripción      | Qué comportamiento se ha detectado               |
| Evidencias       | Logs, archivos, capturas, conexiones, etc.       |
| Impacto          | Posibles consecuencias                           |
| Estado           | Abierto / En investigación / Contenido / Cerrado |
| Responsable      | Persona encargada de la investigación            |

A partir de este punto comienza la **investigación práctica del incidente**. Las evidencias obtenidas en el laboratorio serán las que permitan completar esta información.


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
