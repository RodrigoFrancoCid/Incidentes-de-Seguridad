# GESTIÓN DE UN INCIDENTE DE CIBERSEGURIDAD

## Trabajo práctico de ciberseguridad

---








**Alumno:** Rodrigo Franco Cid  
**Curso:** Máster en Ciberseguridad  
**Año académico:** 2026  
**Fecha:** 3 Diciembre de 2026

---




















# Índice

1. [Introducción](#introducción)

2. [Prevención y concienciación](#1-prevención-y-concienciación)
   - [1.1. Identificación de riesgos y amenazas](#11-identificación-de-riesgos-y-amenazas)
   - [1.2. Normas de seguridad para los puestos de trabajo](#12-normas-de-seguridad-para-los-puestos-de-trabajo)
   - [1.3. Plan de formación y concienciación](#13-plan-de-formación-y-concienciación)
   - [1.4. Material de concienciación](#14-material-de-concienciación)
   - [1.5. Explicación de conceptos de criptografía](#15-explicación-de-conceptos-de-criptografía)

3. [Detección y auditoría](#2-detección-y-auditoría)
   - [2.1. Clasificación y gravedad](#21-clasificación-y-gravedad)
   - [2.2. Sistemas y servicios utilizados](#22-sistemas-y-servicios-utilizados)
   - [2.3. Herramientas de detección y monitorización](#23-herramientas-de-detección-y-monitorización)
   - [2.4. Logs y evidencias](#24-logs-y-evidencias)
   - [2.5. OSINT](#25-osint)
   - [2.6. Registro de las pruebas](#26-registro-de-las-pruebas)

4. [Investigación y análisis](#3-investigación-y-análisis)
   - [3.1. Evidencias que sería necesario recopilar](#31-evidencias-que-sería-necesario-recopilar)
   - [3.2. Preservación de la integridad](#32-preservación-de-la-integridad)
   - [3.3. Investigación de un archivo](#33-investigación-de-un-archivo)
   - [3.4. Análisis de las comunicaciones](#34-análisis-de-las-comunicaciones)
   - [3.5. Configuración de HTTPS](#35-configuración-de-https)
   - [3.6. Análisis HTTPS mediante Wireshark](#36-análisis-https-mediante-wireshark)
   - [3.7. Cadena de custodia](#37-cadena-de-custodia)

5. [Respuesta y recuperación](#4-respuesta-y-recuperación)
   - [4.1. Aislamiento de equipos afectados](#41-aislamiento-de-equipos-afectados)
   - [4.2. Bloqueo de conexiones maliciosas](#42-bloqueo-de-conexiones-maliciosas)
   - [4.3. Revocación de credenciales](#43-revocación-de-credenciales)
   - [4.4. Eliminación de la amenaza](#44-eliminación-de-la-amenaza)
   - [4.5. Recuperación](#45-recuperación)
   - [4.6. Medidas para evitar nuevos incidentes](#46-medidas-para-evitar-nuevos-incidentes)
   - [4.7. Ciberresiliencia](#47-ciberresiliencia)

6. [Notificación y organismos de respuesta](#5-notificación-y-organismos-de-respuesta)
   - [5.1. Comunicación interna](#51-comunicación-interna)
   - [5.2. Notificación de brechas de datos personales](#52-notificación-de-brechas-de-datos-personales)
   - [5.3. CERT/CSIRT](#53-certcsirt)
   - [5.4. Equipos de respuesta](#54-equipos-de-respuesta)

7. [Simulación](#6-simulación)
   - [6.1. Situación inicial](#61-situación-inicial)
   - [6.2. Reunión del equipo de respuesta](#62-reunión-del-equipo-de-respuesta)
   - [6.3. Decisiones](#63-decisiones)

8. [Conclusiones](#conclusiones)

---

# Trabajo práctico: Gestión de un incidente de ciberseguridad

## Introducción

Este trabajo tiene como objetivo aplicar de forma práctica diferentes conceptos relacionados con la prevención, detección, investigación y gestión de incidentes de ciberseguridad.

En lugar de basar todo el trabajo en un incidente ficticio, se ha utilizado un **laboratorio controlado**, formado por dos máquinas Kali Linux conectadas en una red privada:

| Equipo | Dirección IP | Función                                            |
| ------ | ------------ | -------------------------------------------------- |
| Kali 1 | `10.0.0.20`  | Servidor y equipo principal del laboratorio        |
| Kali 2 | `10.0.0.10`  | Equipo cliente utilizado para realizar las pruebas |

Durante el trabajo se han utilizado herramientas reales como:

- GnuPG (`gpg`)
- `sha256sum`
- OpenSSL
- Apache
- Wireshark
- Terminal Linux

Las principales prácticas realizadas han sido:

1. **Cifrado asimétrico con GPG**, utilizando claves pública y privada.
2. **Comprobación de integridad mediante SHA-256**.
3. **Configuración de HTTPS mediante Apache y un certificado digital**.
4. **Comparación entre HTTP y HTTPS mediante Wireshark**.

Estas prácticas permiten relacionar directamente los conceptos teóricos de criptografía, integridad, certificados digitales, cifrado de comunicaciones y análisis de tráfico con resultados observables.

---

# 1. Prevención y concienciación

## 1.1. Identificación de riesgos y amenazas

La seguridad de una organización debe comenzar antes de que ocurra un incidente. Algunos de los principales riesgos que pueden afectar a una empresa son:

| Riesgo                           | Descripción                                                      | Consecuencia                                    |
| -------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------- |
| Phishing                         | Correos que intentan hacerse pasar por comunicaciones legítimas. | Robo de credenciales o instalación de malware.  |
| Malware                          | Software diseñado para realizar acciones no autorizadas.         | Compromiso de equipos o pérdida de información. |
| Robo de credenciales             | Obtención de usuarios y contraseñas.                             | Acceso no autorizado.                           |
| Acceso no autorizado             | Entrada a sistemas o servicios sin permiso.                      | Pérdida de confidencialidad o control.          |
| Exfiltración                     | Extracción de información hacia otro sistema.                    | Pérdida de información sensible.                |
| Interceptación de comunicaciones | Captura del tráfico de red.                                      | Exposición de credenciales o información.       |
| Configuración insegura           | Servicios o sistemas configurados incorrectamente.               | Aumento de la superficie de ataque.             |
| Error humano                     | Errores de los usuarios o incumplimiento de procedimientos.      | Facilita otros ataques.                         |

Durante las prácticas realizadas se ha podido comprobar de forma directa uno de estos riesgos: la **exposición de información cuando se utiliza HTTP sin cifrado**.

En la práctica HTTP se creó un formulario de autenticación y se analizó el tráfico mediante Wireshark. La información introducida en el formulario pudo observarse directamente en la captura.

Esto demuestra que un problema de configuración aparentemente sencillo puede provocar una exposición de información sensible.

---

## 1.2. Normas de seguridad para los puestos de trabajo

Los trabajadores deben seguir unas normas básicas para reducir los riesgos de seguridad:

- No abrir archivos adjuntos sospechosos.
- Comprobar el remitente antes de responder a un correo.
- No pulsar enlaces cuya procedencia no esté clara.
- No introducir credenciales en páginas no verificadas.
- Utilizar contraseñas seguras y diferentes.
- Activar MFA cuando esté disponible.
- No compartir contraseñas.
- No instalar software sin autorización.
- Mantener actualizados los sistemas y aplicaciones.
- Utilizar antivirus y mecanismos de protección disponibles.
- No conectar dispositivos USB desconocidos.
- Bloquear el equipo cuando quede desatendido.
- Utilizar únicamente los recursos compartidos necesarios.
- Comunicar inmediatamente cualquier comportamiento extraño.

Una norma especialmente importante es:

> **Ante la duda, no interactuar con el archivo, enlace o página y comunicarlo al responsable de seguridad o informática.**

También debe prestarse especial atención a la seguridad de las comunicaciones. Siempre que se transmitan credenciales o información sensible a través de una aplicación web, debe utilizarse un protocolo seguro como HTTPS.

La práctica realizada con Wireshark demuestra por qué esta norma es necesaria.

---

## 1.3. Plan de formación y concienciación

La formación debe ser breve, práctica y periódica.

| Formación         | Contenido                                        |
| ----------------- | ------------------------------------------------ |
| Phishing          | Identificación de correos y enlaces sospechosos. |
| Contraseñas       | Contraseñas seguras, reutilización y MFA.        |
| Malware           | Riesgos de ejecutar archivos desconocidos.       |
| Navegación segura | Diferencias entre HTTP y HTTPS.                  |
| Información       | Protección de documentos y datos personales.     |
| Incidentes        | Cómo comunicar un posible incidente.             |

Se recomienda realizar pequeñas demostraciones prácticas para que los empleados puedan observar las consecuencias de una mala configuración.

Por ejemplo, la práctica realizada en este trabajo permite enseñar de forma visual que una contraseña enviada mediante HTTP puede quedar expuesta en una captura de red, mientras que mediante HTTPS el contenido de la comunicación queda protegido mediante TLS.

De esta forma, la formación no se limita a explicar que HTTPS es más seguro, sino que muestra directamente **qué puede llegar a observar un tercero en cada caso**.

---

## 1.4. Material de concienciación

### ⚠️ ANTES DE HACER CLIC, PIENSA

**¿Conozco al remitente?**

**¿Esperaba este archivo?**

**¿El enlace parece legítimo?**

**¿Me están pidiendo una contraseña o información sensible?**

Si algo no encaja:

> **NO HAGAS CLIC → NO ABRAS EL ARCHIVO → AVISA A INFORMÁTICA**

### Recomendaciones

- Un correo puede parecer legítimo y ser falso.
- Un archivo aparentemente normal puede contener malware.
- Nunca se deben compartir las credenciales.
- Las páginas que solicitan información sensible deben utilizar HTTPS.
- Informar rápidamente de un error puede evitar que un incidente empeore.

---

## 1.5. Explicación de conceptos de criptografía

| Concepto            | ¿Para qué sirve?                                                                      | Ejemplo                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Cifrado simétrico   | Utiliza la misma clave para cifrar y descifrar.                                       | Una caja que se abre y cierra con la misma llave.                                             |
| Cifrado asimétrico  | Utiliza una clave pública y una clave privada.                                        | Un buzón donde cualquiera puede introducir un mensaje pero solo el propietario puede abrirlo. |
| Hash                | Permite comprobar la integridad de una información.                                   | Una huella digital del archivo.                                                               |
| Certificado digital | Permite asociar una identidad con una clave pública.                                  | Una identificación digital.                                                                   |
| Firma electrónica   | Permite comprobar la identidad del firmante y la integridad del contenido firmado.    | La firma de un documento.                                                                     |
| PKI                 | Infraestructura que permite gestionar certificados, claves y relaciones de confianza. | Una infraestructura que valida identidades digitales.                                         |
| Diffie-Hellman      | Permite establecer un secreto compartido sin transmitir directamente dicho secreto.   | Dos personas consiguen compartir un secreto sin enviarlo directamente.                        |

### Aplicación práctica

Durante el laboratorio se ha utilizado **GPG** para demostrar el funcionamiento del cifrado asimétrico.

También se ha utilizado **SHA-256** para comprobar la integridad de una clave pública.

Finalmente, mediante **HTTPS**, Apache ha utilizado un certificado digital para establecer una comunicación TLS.

Por tanto, los conceptos anteriores no se han estudiado únicamente de forma teórica, sino que se han aplicado en un entorno real de laboratorio.

---

# 2. Detección y auditoría

## 2.1. Clasificación y gravedad

os resultados obtenidos permiten demostrar vulnerabilidades y riesgos que, en un entorno empresarial real, podrían formar parte de un incidente de seguridad.

El ejemplo más claro es la práctica HTTP:

- se envió información mediante HTTP;
- se capturó el tráfico;
- se comprobó que la información del formulario podía observarse.

Si esto ocurriera con credenciales reales, existiría un riesgo de exposición de información.

---

## 2.2. Sistemas y servicios utilizados

El laboratorio está formado por dos máquinas Kali Linux:

| Equipo        | IP          | Uso                               |
| ------------- | ----------- | --------------------------------- |
| Kali servidor | `10.0.0.20` | Apache, GPG y configuración HTTPS |
| Kali cliente  | `10.0.0.10` | Cliente web y operaciones GPG     |

Servicios y herramientas utilizadas:

- Apache HTTP Server.
- HTTP sobre puerto `80`.
- HTTPS sobre puerto `443`.
- GnuPG.
- OpenSSL.
- Wireshark.
- SHA-256.

---

## 2.3. Herramientas de detección y monitorización

Las principales herramientas utilizadas son:

| Herramienta  | Utilidad                                 |
| ------------ | ---------------------------------------- |
| Wireshark    | Captura y análisis de tráfico de red.    |
| Apache       | Servicio web utilizado para HTTP/HTTPS.  |
| OpenSSL      | Creación y comprobación del certificado. |
| GPG          | Cifrado, descifrado y gestión de claves. |
| `sha256sum`  | Cálculo de hashes SHA-256.               |
| `ss`         | Consulta de puertos y conexiones de red. |
| `journalctl` | Consulta de registros del sistema.       |

En las prácticas realizadas, Wireshark ha sido especialmente importante porque ha permitido comprobar directamente la diferencia entre una comunicación HTTP y una comunicación HTTPS.

---

## 2.4. Logs y evidencias

En una investigación real se deberían consultar diferentes fuentes:

### Registros del sistema

Permiten conocer:

- servicios iniciados;
- errores;
- autenticaciones;
- cambios relevantes;
- actividad de los servicios.

### Registros del servidor web

Apache puede registrar las peticiones realizadas por los clientes y los errores producidos.

### Tráfico de red

Wireshark permite observar las comunicaciones y analizar:

- IP origen;
- IP destino;
- puertos;
- protocolos;
- establecimiento de conexiones;
- tráfico TLS;
- datos que puedan viajar sin cifrar.

### Archivos

Los archivos pueden analizarse mediante:

```bash
sha256sum archivo
```

para obtener una huella digital y comprobar posteriormente si han sido modificados.

---

## 2.5. OSINT

Cuando durante una investigación se obtienen indicadores como direcciones IP públicas, dominios, hashes o nombres de archivos sospechosos, pueden utilizarse fuentes públicas para obtener información adicional.

Algunas fuentes pueden proporcionar:

- reputación de una IP;
- información sobre dominios;
- registros DNS;
- información de certificados;
- asociación con malware conocido.

Sin embargo, la información OSINT debe considerarse un **indicio** y no una prueba definitiva.

En el laboratorio realizado las direcciones `10.0.0.10` y `10.0.0.20` pertenecen a una red privada de laboratorio, por lo que no tendría sentido tratarlas como direcciones públicas maliciosas ni atribuirles una reputación externa.

---

## 2.6. Registro de las pruebas

Para documentar las actividades se puede utilizar una ficha como la siguiente:

| Campo        | Información                                   |
| ------------ | --------------------------------------------- |
| ID           | LAB-01                                        |
| Fecha        | 03/12/2026                                    |
| Sistema      | Kali Linux                                    |
| Descripción  | Prácticas de cifrado y comunicaciones seguras |
| Herramientas | GPG, SHA-256, Apache, OpenSSL, Wireshark      |
| Evidencias   | Capturas de terminal y Wireshark              |
| Resultado    | Correcto                                      |
| Estado       | Finalizado                                    |
| Responsable  | Alumno                                        |

---

# 3. Investigación y análisis

## 3.1. Evidencias que sería necesario recopilar

En una investigación real se deberían recopilar, entre otras, las siguientes evidencias:

- Correos electrónicos sospechosos.
- Archivos adjuntos.
- Hashes de los archivos.
- Logs del sistema.
- Logs del antivirus.
- Logs del firewall.
- Conexiones de red.
- Procesos ejecutándose.
- Direcciones IP y dominios.
- Archivos creados o modificados.
- Información de cuentas.
- Capturas de tráfico.
- Configuración de servicios.

Las evidencias deben conservarse sin modificar el original siempre que sea posible.

---

## 3.2. Preservación de la integridad

Una de las técnicas utilizadas durante este laboratorio ha sido SHA-256.

Por ejemplo, para calcular el hash de la clave pública exportada:

```bash
sha256sum clave_publica.asc
```

Se obtuvo:

```text
93923835c780f4d88fafe6d0cc95911cad923c4a6b592cbb86fe898355c0fdfa
```

Este valor permite comprobar posteriormente que el contenido del archivo no ha cambiado.

### Evidencia

**Captura: `5-hash de clave publica.png`**

<img src="capturas/practica GPG/5- hash de clave publica.png"></img>

El hash no permite recuperar el contenido original del archivo. Su utilidad consiste en disponer de una huella que permita detectar modificaciones.

---

## 3.3. Investigación de un archivo

En la práctica GPG se creó el archivo:

```text
mesnaje-secreto.txt
```

Posteriormente se cifró utilizando la clave pública del destinatario.

El resultado fue un archivo cifrado:

```text
mesnaje-secreto.txt.cifrado
```

El contenido cifrado no se utilizó directamente como información legible, sino que fue necesario disponer de la clave privada correspondiente para recuperar el contenido original.

### Proceso realizado

```text
mensaje-secreto.txt
          |
          | clave pública
          v
mesnaje-secreto.txt.cifrado
          |
          | transferencia
          v
       10.0.0.20
          |
          | clave privada
          v
mesnaje-secreto.txt.descifrado
```

### Evidencias

**Creación de las claves:**

<img src="capturas/practica GPG/1-creamos la claves.png"></img>

**Comprobación de clave pública y privada:**

<img src="capturas/practica GPG/2 clave pub y priv.png"></img>

**Exportación de la clave pública:**

<img src="capturas/practica GPG/3-export clave publica.png"></img>

**envío de la clave:**

<img src="capturas/practica GPG/6- enviamos clave publica.png"></img>

**comprobación en el segundo equipo:**

<img src="capturas/practica GPG/7- verificamos.png"></img>

**Importación de la clave:**

<img src="capturas/practica GPG/8- importamos clave y mostramos.png"></img>

**Creación y cifrado del mensaje:**

<img src="capturas/practica GPG/9- creamos mensaje y encriptamos.png"></img>

**Transferencia del archivo cifrado:**

<img src="capturas/practica GPG/10- enviamos el mesaje cifrado.png"></img>

**Descifrado con la clave privada:**

<img src="capturas/practica GPG/11- desencriptamos.png"></img>

**Resultado final:**

<img src="capturas/practica GPG/12- Resultado.png"></img>

---

## 3.4. Análisis de las comunicaciones mediante HTTP

Para comprobar los riesgos de transmitir información sin cifrar, se realizó una primera práctica utilizando HTTP.

### 1. Creación de la página de login

En la máquina servidor (`10.0.0.20`) se creó una página web llamada `login.html` dentro del directorio utilizado por Apache para publicar contenido web:

```text
/var/www/html/login.html
```

La página contenía un formulario de inicio de sesión con campos para introducir un usuario y una contraseña ficticios.

**Evidencia: creación del archivo login.html**

<img src="capturas/practica HTTP-HTTPS/1-creamos login.html.png"></img>

### 2. Acceso desde la máquina cliente

Desde la segunda máquina Kali (`10.0.0.10`) se abrió un navegador y se accedió a la página mediante la siguiente dirección:

```text
http://10.0.0.20/login.html
```

Se comprobó que la página se mostraba correctamente desde el equipo cliente.

**Evidencia: acceso a la página desde el cliente**

<img src="capturas/practica HTTP-HTTPS/2- abrimos el login.png"></img>

### 3. Captura de la petición POST con Wireshark

Con la página funcionando, se utilizó Wireshark para capturar el tráfico de red generado al enviar el formulario.

Al introducir los datos ficticios y pulsar el botón de acceso, se generó una petición HTTP POST.

En la captura fue posible observar el contenido enviado por el formulario, incluyendo el usuario y la contraseña introducidos.

**Evidencia: captura HTTP mediante Wireshark**

<img src="capturas/practica HTTP-HTTPS/3- prueba wireshark http.png"></img>

Esta prueba demuestra que, cuando se utiliza HTTP, la información transmitida no está cifrada y puede quedar expuesta a cualquier persona que consiga capturar el tráfico de red.

---

## 3.5. Configuración de HTTPS mediante un certificado digital

Después de comprobar los riesgos de HTTP, se configuró Apache para permitir el acceso a la misma página mediante HTTPS.

### 1. Creación del certificado autofirmado

En la máquina servidor se utilizó OpenSSL para generar un certificado autofirmado y su correspondiente clave privada.

El comando utilizado fue:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/ssl/private/laboratorio.key \
-out /etc/ssl/certs/laboratorio.crt
```

Durante el proceso se introdujeron los datos solicitados para generar el certificado. Como nombre común (Common Name) se utilizó la dirección IP del servidor, localidad y provincia: Madrid y el resto se dejó en blanco:

```text
10.0.0.20
```

Se generaron dos archivos:

- `laboratorio.key`: clave privada utilizada por Apache.
- `laboratorio.crt`: certificado digital utilizado durante la conexión HTTPS.

**Evidencia: creación del certificado**

<img src="capturas/practica HTTP-HTTPS/4-creamos certidicado para https.png"></img>

### 2. Configuración del certificado en Apache

Una vez generado el certificado, se modificó la configuración SSL de Apache para utilizar los archivos creados anteriormente.

Se sustituyeron las rutas del certificado y de la clave privada por las siguientes:

```text
SSLCertificateFile /etc/ssl/certs/laboratorio.crt
SSLCertificateKeyFile /etc/ssl/private/laboratorio.key
```

De esta forma, Apache quedó configurado para utilizar nuestro propio certificado en las conexiones HTTPS.

**Evidencia: modificación de la configuración de Apache**

<img src="capturas/practica HTTP-HTTPS/5- cambiamos el certidicado de apache.png"></img>

### 3. Acceso a la página mediante HTTPS

Desde la máquina cliente se accedió de nuevo a la misma página de login, pero esta vez utilizando HTTPS:

```text
https://10.0.0.20/login.html
```

Se comprobó que la página se cargaba correctamente mediante el protocolo seguro.

**Evidencia: acceso a la página mediante HTTPS**

<img src="capturas/practica HTTP-HTTPS/6-abrimos la web https.png"></img>

### 4. Comprobación del certificado

Desde el navegador se consultó la información del certificado utilizado por la página.

Se pudo comprobar que se estaba utilizando el certificado generado anteriormente para el servidor.

Sin embargo, el navegador continuaba mostrando un aviso indicando que la conexión no era completamente segura o que el certificado no era de confianza.

Esto ocurre porque el certificado utilizado es **autofirmado**: ha sido generado por nosotros mismos y no está firmado por una autoridad certificadora (CA) reconocida por el navegador.

Es importante diferenciar ambos aspectos:

- **La conexión sí utiliza HTTPS:** los datos de la comunicación están protegidos mediante TLS.
- **El certificado no está validado por una CA de confianza:** el navegador no puede verificar su confianza mediante una autoridad certificadora reconocida.

Por tanto, el aviso del navegador no significa que Apache no esté utilizando HTTPS, sino que existe un problema de confianza en la identidad del certificado.

**Evidencia: comprobación de nuestro certificado**

<img src="capturas/practica HTTP-HTTPS/7-certificado creado nuestro.png"></img>

---

## 3.6. Análisis del tráfico HTTPS mediante Wireshark

Una vez comprobado que la página funcionaba mediante HTTPS, se realizó una segunda captura de tráfico para comparar los resultados con la práctica HTTP.

Desde el equipo cliente se accedió a:

```text
https://10.0.0.20/login.html
```

Se introdujeron nuevamente datos ficticios en el formulario y se capturó la comunicación mediante Wireshark.

Para localizar el tráfico relacionado con la conexión segura se utilizó el filtro:

```text
tls
```

En la captura se pudieron observar diferentes elementos del protocolo TLS, entre ellos:

```text
TLSv1.3
Client Hello
Server Hello
Application Data
```

**Evidencia: captura HTTPS mediante Wireshark**

<img src="capturas/practica HTTP-HTTPS/8-wireshrak resultado https.png"></img>

A diferencia de la práctica HTTP, no aparece el contenido del formulario como texto legible.

Esto demuestra de forma práctica que:

- HTTP permite observar el contenido de las peticiones sin cifrar.
- HTTPS utiliza TLS para proteger el contenido de la comunicación.
- Wireshark continúa permitiendo observar metadatos de la comunicación.
- El contenido de la aplicación queda protegido frente a una simple captura de tráfico.

---

## 3.7. Cadena de custodia

En una investigación real, cada evidencia debería quedar documentada desde el momento de su obtención.

Se recomienda registrar:

| Campo         | Ejemplo                |
| ------------- | ---------------------- |
| Identificador | E-001                  |
| Fecha y hora  | Fecha de obtención     |
| Sistema       | Equipo donde se obtuvo |
| Evidencia     | Archivo, captura o log |
| Responsable   | Persona que la obtiene |
| Hash          | SHA-256                |
| Ubicación     | Ruta de almacenamiento |
| Observaciones | Información relevante  |

Las evidencias originales no deberían modificarse. Cuando sea posible, se trabajaría sobre copias y se comprobaría su integridad mediante hashes.

---

# 4. Respuesta y recuperación

Aunque las prácticas realizadas son controladas y no corresponden a un incidente real, permiten establecer un procedimiento de respuesta que podría utilizarse en una organización.

## 4.1. Aislamiento de equipos afectados

Ante la sospecha de compromiso:

1. Identificar los equipos afectados.
2. Desconectarlos de la red cuando sea necesario.
3. Evitar apagar o modificar el sistema sin valorar previamente las consecuencias forenses.
4. Mantener los equipos disponibles para la investigación.
5. Registrar las acciones realizadas.

El objetivo inicial es evitar que el incidente continúe propagándose.

---

## 4.2. Bloqueo de conexiones maliciosas

Una vez identificadas las comunicaciones relacionadas con el incidente:

1. Identificar IPs, dominios y puertos.
2. Comprobar que realmente están relacionados con la actividad.
3. Bloquear las comunicaciones mediante firewall u otros controles.
4. Comprobar que el bloqueo funciona.
5. Registrar la modificación.

No se deben bloquear indicadores sin analizarlos previamente, ya que podrían producirse interrupciones de servicios legítimos.

---

## 4.3. Revocación de credenciales

Si existe sospecha de robo de credenciales:

- Cambiar las contraseñas afectadas.
- Revocar sesiones activas.
- Revocar tokens cuando corresponda.
- Revisar accesos recientes.
- Activar MFA.
- Comprobar si las mismas credenciales se han utilizado en otros servicios.

Las credenciales comprometidas deben considerarse no fiables hasta que se haya realizado su recuperación.

---

## 4.4. Eliminación de la amenaza

Una vez recopiladas las evidencias necesarias:

1. Identificar el malware o mecanismo utilizado.
2. Eliminar archivos maliciosos.
3. Eliminar mecanismos de persistencia.
4. Aplicar actualizaciones.
5. Revisar configuraciones.
6. Comprobar que no quedan procesos o servicios sospechosos.

La eliminación debe realizarse después de recopilar las evidencias necesarias para evitar destruir información útil para la investigación.

---

## 4.5. Recuperación

La recuperación debe realizarse de forma controlada:

1. Restaurar los sistemas desde copias confiables.
2. Aplicar actualizaciones.
3. Cambiar credenciales afectadas.
4. Comprobar los servicios.
5. Monitorizar el comportamiento posterior.
6. Confirmar que no existen nuevas conexiones sospechosas.
7. Incorporar el sistema progresivamente a producción.

No se debe priorizar simplemente volver a poner el servicio en funcionamiento si todavía existe riesgo de que el atacante mantenga acceso.

---

## 4.6. Medidas para evitar nuevos incidentes

Después del incidente se deberían aplicar medidas como:

- MFA.
- Formación periódica.
- Segmentación de red.
- Mínimo privilegio.
- Actualizaciones.
- Antivirus/EDR.
- Monitorización.
- Copias de seguridad.
- Revisión de permisos.
- Uso obligatorio de HTTPS.
- Cifrado de información sensible.
- Procedimientos de respuesta ante incidentes.

Las prácticas realizadas en este laboratorio demuestran precisamente la importancia de algunas de estas medidas.

---

## 4.7. Ciberresiliencia

La ciberresiliencia puede dividirse en cuatro principios:

| Principio    | Aplicación                                                  |
| ------------ | ----------------------------------------------------------- |
| Anticipación | Identificar riesgos y preparar medidas antes del incidente. |
| Resistencia  | Mantener los sistemas protegidos y limitar el impacto.      |
| Recuperación | Restaurar los sistemas después del incidente.               |
| Evolución    | Aprender de lo ocurrido y mejorar las medidas existentes.   |

La evolución es especialmente importante. Un incidente no debería terminar únicamente con la recuperación del sistema, sino con la aplicación de mejoras para reducir la probabilidad de que vuelva a ocurrir.

---

# 5. Notificación y organismos de respuesta

## 5.1. Comunicación interna

Un posible modelo de comunicación interna sería:

**Asunto:** Incidente de seguridad – Comunicación interna

> Se ha detectado una actividad anómala que puede afectar a los sistemas de la organización.
>
> El equipo de seguridad está investigando el alcance del incidente.
>
> Mientras dure la investigación, los empleados deberán evitar realizar acciones sobre equipos afectados y comunicar cualquier comportamiento extraño al departamento de informática.
>
> Se informará de las medidas adicionales que deban aplicarse y de la evolución del incidente.

La comunicación debe ser clara y evitar difundir información no confirmada.

---

## 5.2. Notificación de brechas de datos personales

Si durante un incidente se produce una violación de seguridad que afecte a datos personales, la organización debe analizar si existe obligación de notificación.

En particular, debe valorarse:

- qué datos personales se han visto afectados;
- cuántas personas están afectadas;
- qué consecuencias puede tener la brecha;
- si existe riesgo para los derechos y libertades de las personas.

Cuando corresponda, la brecha debe notificarse a la autoridad de control dentro del plazo legal aplicable.

En España, la autoridad de protección de datos para estos casos es la **Agencia Española de Protección de Datos (AEPD)**.

La organización también debe documentar internamente las brechas, incluso cuando finalmente determine que no es necesario realizar una notificación a la autoridad.

---

## 5.3. CERT/CSIRT

Los CERT/CSIRT son equipos especializados en respuesta ante incidentes de seguridad informática.

Entre sus funciones pueden encontrarse:

- recepción y análisis de incidentes;
- coordinación de respuestas;
- análisis de amenazas;
- emisión de alertas;
- difusión de recomendaciones;
- intercambio de información sobre incidentes;
- apoyo técnico a organizaciones afectadas.

En España existen equipos de referencia como **INCIBE-CERT** y el **CCN-CERT**.

---

## 5.4. Equipos de respuesta

### INCIBE-CERT

INCIBE-CERT presta servicios relacionados con la prevención, detección y respuesta ante incidentes de ciberseguridad, especialmente dirigidos al tejido empresarial y ciudadanos.

Puede proporcionar:

- información sobre amenazas;
- avisos de seguridad;
- apoyo ante incidentes;
- recomendaciones;
- coordinación en determinados incidentes.

### CCN-CERT

CCN-CERT está especializado en la prevención, detección y respuesta ante incidentes que afectan al ámbito de las administraciones públicas y organizaciones relacionadas con el ámbito de seguridad nacional.

Entre sus funciones se encuentran:

- respuesta ante incidentes;
- análisis de amenazas;
- publicación de alertas;
- recomendaciones de seguridad;
- coordinación y apoyo técnico.

La selección del equipo adecuado dependerá del tipo de organización y del incidente.

---

# 6. Simulación

## 6.1. Situación inicial

Se plantea una situación en la que una organización detecta actividad sospechosa en uno de sus equipos.

Durante la investigación aparecen nuevas circunstancias:

1. Se descubre otro equipo potencialmente afectado.
2. Aparecen indicios de posible extracción de información.
3. Existe la posibilidad de que el atacante todavía mantenga acceso.
4. La dirección solicita recuperar los servicios inmediatamente.

---

## 6.2. Reunión del equipo de respuesta

### Responsable de seguridad

> Hemos detectado indicios de compromiso en un segundo equipo. Antes de restaurar los servicios debemos determinar si existe todavía acceso activo.

### Responsable de sistemas

> Podemos aislar los equipos afectados y mantener los servicios críticos separados mientras investigamos.

### Responsable de datos

> Los indicios de extracción pueden implicar datos personales. Debemos determinar qué información puede haber quedado expuesta y documentar el incidente.

### Dirección

> Necesitamos recuperar los servicios cuanto antes porque la actividad de la empresa está afectada.

### Responsable de seguridad

> La recuperación inmediata sin contener primero el incidente podría permitir que el atacante mantuviera el acceso. Propongo aislar los sistemas afectados, preservar las evidencias y recuperar primero los servicios que podamos considerar seguros.

---

## 6.3. Decisiones

### 1. Segundo equipo infectado

Se debe:

- aislar el segundo equipo;
- conservar las evidencias;
- comprobar conexiones;
- revisar procesos;
- determinar el vector de entrada;
- comprobar si existe persistencia.

### 2. Indicios de extracción

Se debe:

- identificar qué información puede haberse extraído;
- revisar logs;
- analizar conexiones;
- preservar las evidencias;
- determinar si existen datos personales afectados.

### 3. Atacante con posible acceso

No se debe asumir que el incidente ha terminado.

Se deben:

- revocar credenciales;
- cerrar sesiones;
- bloquear indicadores identificados;
- revisar mecanismos de persistencia;
- monitorizar la infraestructura.

### 4. Recuperación urgente

La prioridad debe ser:

```text
Contención
    ↓
Investigación
    ↓
Erradicación
    ↓
Recuperación segura
    ↓
Monitorización
```

La recuperación no debe realizarse de forma que vuelva a exponer los sistemas al atacante.

---

# Conclusiones

El trabajo ha permitido aplicar de forma práctica varios conceptos fundamentales de ciberseguridad.

La primera práctica ha demostrado el funcionamiento del **cifrado asimétrico mediante GPG**. Se creó un par de claves RSA, se distribuyó únicamente la clave pública, se cifró un documento y posteriormente se recuperó su contenido mediante la clave privada correspondiente.

También se utilizó **SHA-256** para comprobar la integridad de la clave pública transferida.

La segunda práctica ha permitido comprobar mediante **Wireshark** la diferencia entre HTTP y HTTPS. En HTTP fue posible observar directamente los datos enviados mediante el formulario. En HTTPS se observó tráfico TLS 1.3 y datos de aplicación cifrados, sin poder observar directamente las credenciales.

Además, se creó un certificado digital y se configuró Apache para utilizar HTTPS.

Estas pruebas permiten comprobar que la ciberseguridad no depende únicamente de conceptos teóricos. La configuración de servicios, el uso correcto del cifrado, la protección de las comunicaciones, la comprobación de la integridad y la monitorización de la red tienen una relación directa con la seguridad de los sistemas.

Como continuación del laboratorio se puede añadir una práctica de **firma digital con GPG**, utilizando las mismas claves creadas anteriormente. Esto permitiría completar experimentalmente el concepto de firma electrónica y demostrar cómo se verifica la autenticidad e integridad de un archivo.
