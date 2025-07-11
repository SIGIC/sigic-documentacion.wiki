## Objetivo  
Establecer un marco técnico de referencia que oriente el desarrollo seguro de aplicaciones en el sistema SIGIC, promoviendo la implementación de controles que protejan los datos geoespaciales y minimicen riesgos de seguridad conforme a los lineamientos definidos por OWASP.

## Contexto  
El sistema **SIGIC** se concibe como una plataforma tecnológica integral orientada a la gestión, análisis y visualización de información geoespacial. Su diseño contempla la interoperabilidad entre múltiples fuentes de datos, la interacción entre distintos niveles de usuario y la exposición de funcionalidades críticas a través de aplicaciones web y servicios API.  

En este entorno, la seguridad adquiere un papel indispensable. La naturaleza sensible de los datos manejados (particularmente aquellos vinculados a la localización, el territorio, la infraestructura o información operativa) exige establecer controles estrictos que aseguren la confidencialidad, integridad y disponibilidad de los recursos del sistema.  

El contexto operativo del SIGIC implica una arquitectura distribuida, con componentes desplegados en distintos entornos (desarrollo, pruebas, producción) y potencialmente expuestos a Internet o a redes institucionales. Este escenario incrementa la superficie de ataque y, con ello, la necesidad de aplicar estándares de seguridad reconocidos y consistentes en todos los niveles del sistema.  

Frente a este panorama, el presente estándar proporciona un marco de referencia que permite aplicar medidas de seguridad basadas en principios de diseño seguro, mitigación de riesgos y cumplimiento normativo. 

## Alcance  
Este estándar aplica al ciclo de vida del desarrollo de software del sistema SIGIC, incluyendo el diseño, construcción, pruebas, despliegue y mantenimiento de aplicaciones web, APIs y servicios que manejen datos geoespaciales o información sensible.  

Es de aplicación obligatoria en:  
- Nuevos desarrollos, internos o contratados a terceros.  
- Cambios o refactorizaciones con impacto en la seguridad.  
- Integraciones externas que interactúen con la plataforma SIGIC.  

Cubre funcionalidades como:  
- Visualización geoespacial (geovisores, mapas, capas WMS/WFS).  
- Control de acceso, autenticación y manejo de datos confidenciales.  
- Infraestructura técnica que procese o almacene dicha información.  

Esta seccion esta sujeta a revisión y mejora continua, y puede adoptarse como marco de referencia para futuros proyectos desarrollados por CentroGeo con características similares.

## Definiciones  

| **Término** | **Definición** |
|-------------|----------------|
| **SIGIC** | Sistema Integral de Gestión de Información Científica |
| **Datos sensibles** | Información cuyo acceso o exposición no autorizada puede comprometer la privacidad, la seguridad institucional o los intereses operativos. |
| **Vulnerabilidad** | Fallo o debilidad técnica en un sistema que puede ser explotado por un atacante para comprometer su seguridad. |
| **Amenaza** | Cualquier circunstancia o evento con el potencial de afectar negativamente un sistema, ya sea intencional o accidental. |
| **Riesgo** | Probabilidad de que una amenaza explote una vulnerabilidad, causando un impacto negativo. |
| **Hardening** | Proyecto internacional que proporciona guías, estándares y herramientas abiertas para la seguridad de aplicaciones. |
| **OWASP** | Convención que asigna una función específica por archivo, clase o módulo. |
| **ASVS Nivel 2** | Nivel de seguridad recomendado por OWASP para aplicaciones que procesan datos personales o requieren autenticación robusta. |
| **Autenticación** | Validación de la identidad de un usuario mediante contraseñas, tokens o biometría. |
| **Autorización** | Verificación de los permisos que tiene un usuario autenticado para acceder a funciones o recursos específicos. |
| **SAST** | Análisis de seguridad en código fuente (sin ejecución), usado para detectar vulnerabilidades desde etapas tempranas. |
| **DAST** | Análisis de seguridad sobre la aplicación en ejecución, simulando ataques externos. |
| **Geoservicio** | Servicio web (como WMS, WFS) que entrega información geoespacial a través de protocolos estandarizados. |
| **Control de acceso** | Restricción de acceso a funciones, datos o servicios según los permisos definidos para cada rol o usuario. |
| **Logging** | Registro estructurado de eventos relevantes durante la operación de un sistema, útil para trazabilidad y monitoreo de seguridad. |

## Base técnica  
Este estándar se fundamenta en los marcos desarrollados por **OWASP** (Open Worldwide Application Security Project), con el objetivo de establecer un conjunto de controles técnicos consistentes, verificables y alineados con las mejores prácticas internacionales en seguridad de aplicaciones web.  

En particular, se adopta como referencia:  
- El [*OWASP Top 10 (2021)*](https://owasp.org/www-project-top-ten/), utilizado para priorizar las vulnerabilidades más críticas en entornos web.  
- El [*Application Security Verification Standard (ASVS) v4.0.3 – Nivel 2*](https://owasp.org/www-project-application-security-verification-standard/), orientado a sistemas que procesan datos sensibles, requieren autenticación y están expuestos públicamente.  
- La colección [*OWASP Cheat Sheet Series*](https://cheatsheetseries.owasp.org/), que provee lineamientos técnicos aplicables a la implementación segura de funciones clave como autenticación, validación de datos, cifrado y control de acceso.  


A continuación, se presenta un compendio de secciones que conforman los criterios técnicos de seguridad definidos para el desarrollo del sistema SIGIC. 

* [Diseño seguro](#diseño-seguro)
* [Control de acceso quebrantado](#control-de-acceso-quebrantado)
* [Criptografía rota](#criptografía-rota)
* [Fallas en la validación de entradas](#fallas-en-la-validación-de-entradas)
* [Fallos de configuración de seguridad](#fallos-de-configuración-de-seguridad)
* [Vulnerabilidades de componentes](#vulnerabilidades-de-componentes)
* [Fallas de autenticación](#fallas-de-autenticación)
* [Logging y monitoreo insuficientes](#logging-y-monitoreo-insuficientes)
* [Seguridad en datos geoespaciales](#seguridad-en-datos-geoespaciales)
* [Seguridad en APIs y servicios web](#seguridad-en-apis-y-servicios-web)
* [Seguridad en el ciclo de vida del software](#seguridad-en-el-ciclo-de-vida-del-software)

# Diseño Seguro 
## Propósito  
Establecer principios técnicos de diseño seguro aplicables al desarrollo de aplicaciones dentro del sistema SIGIC, con el fin de incorporar la seguridad desde las etapas iniciales del ciclo de vida del software y reducir la exposición a riesgos estructurales.

## Convenciones generales  
* **Principio de mínimo privilegio**  
Todo componente, usuario o servicio debe operar con el nivel mínimo de acceso necesario para cumplir su función.  

* **Defensa en profundidad**  
La arquitectura debe contemplar múltiples capas de control (autenticación, validación, cifrado, monitoreo) de modo que un fallo no comprometa el sistema completo.  

* **Separación de responsabilidades**  
Las funciones críticas deben estar desacopladas: por ejemplo, la lógica de autenticación, procesamiento de datos y acceso a mapas deben estar en módulos distintos.  

* **Definición anticipada de requisitos de seguridad**  
Los requerimientos de seguridad deben identificarse junto con los funcionales, no añadirse de forma reactiva. Esto incluye definir controles para datos sensibles, flujos de autenticación y almacenamiento.  

- **Modelado de amenazas**  
Debe realizarse un análisis de amenazas en etapas tempranas del diseño, al menos en funcionalidades que:  
  - Exponen datos sensibles o geoespaciales.  
  - Interactúan con sistemas externos.  
  - Incluyen funciones administrativas o de alto privilegio.  

**Aislamiento de componentes críticos**  
Servicios como autenticación, bases de datos, almacenamiento de capas o servicios WMS/WFS deben estar aislados lógicamente para evitar movimiento lateral ante una vulnerabilidad.

## Ejemplos representativos (no restrictivos)  
- Separar el módulo de autenticación del visor geoespacial para que, ante un fallo de seguridad, no se comprometa la visualización o edición de capas.  
- Al diseñar un API para exportar rutas, se debe identificar qué capas pueden ser sensibles y aplicar controles específicos antes de su liberación.  
- Aplicar modelado de amenazas a servicios que consumen datos externos (como geocodificadores o API de movilidad) para identificar riesgos de manipulación de entrada o fuga de datos.

## Aplicabilidad  
Estas prácticas aplican a todas las etapas de arquitectura y diseño de sistemas que forman parte del entorno SIGIC, incluyendo:  
- Nuevas funcionalidades o módulos.  
- Refactorizaciones estructurales.  
- Servicios geoespaciales, APIs REST y módulos de autenticación.

## Referencias Normativas  
- [OWASP ASVS v4.0.3 – Sección V1: Architecture, Design & Threat Modeling](https://cheatsheetseries.owasp.org/IndexASVS.html#v1-architecture-design-and-threat-modeling-requirements)  
- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)

# Control de acceso quebrantado

## Propósito  
Establecer convenciones técnicas que prevengan errores en la implementación del control de acceso en el proyecto SIGIC, ya que este mecanismo determina quién puede hacer qué dentro del sistema. Un diseño o aplicación incorrecta podría permitir a usuarios no autorizados acceder, modificar o eliminar información crítica.  
Este tipo de fallo representa el riesgo número uno según el OWASP Top 10, debido a su alta frecuencia en aplicaciones modernas y su potencial impacto en la seguridad del sistema.

## Convenciones generales  

* **Acceso denegado por defecto**  
  Todo recurso o funcionalidad debe estar protegido por defecto y solo ser accesible si el usuario ha sido autenticado y autorizado explícitamente.

* **Validación de permisos en el servidor**  
  Los controles de acceso deben implementarse en el backend. Nunca se debe confiar en que el frontend ocultará o bloqueará acciones.

* **Definición clara de roles**  
  El sistema debe tener roles bien definidos (por ejemplo: usuario, analista, editor, admin) y asociar permisos a cada uno.

* **Control de acceso por recurso**  
  No basta con validar el rol general; debe comprobarse si el usuario tiene acceso a ese recurso específico (por ejemplo, a una capa, zona o funcionalidad concreta).

* **Auditoría de accesos y modificaciones**  
  Las acciones sobre recursos sensibles (visualización, edición, exportación) deben registrarse con información mínima: usuario, fecha/hora, IP y acción realizada.

* **Protección de interfaces administrativas y APIs internas**  
  Las interfaces de gestión o APIs administrativas no deben ser visibles ni accesibles para usuarios no autorizados o que no cuenten con un token válido.

## Ejemplos representativos (no restrictivos)  

- Un usuario que accede al visor geoespacial no debe poder visualizar capas confidenciales a menos que su rol lo permita.  
- La API `/admin/usuarios` solo debe responder a usuarios con rol de administrador, verificado en backend.  
- Si se intenta editar una capa sin permisos, la solicitud debe ser rechazada con un código `403 Forbidden`, y el evento debe registrarse.  
- El frontend puede ocultar botones de funciones restringidas, pero esa no es una medida de seguridad: la verificación debe hacerse en el servidor.

## Aplicabilidad  

Estas convenciones aplican a:

- Aplicaciones web o móviles que usen roles para controlar el acceso a funcionalidades.  
- APIs REST que gestionen recursos del sistema.  
- Interfaces de administración o backend.  
- Cualquier componente que exponga datos clasificados, capas geográficas o acciones de edición/configuración.

## Referencias normativas  

- [OWASP Top 10 – A01: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)  
- [OWASP Authorization Control Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)  
- [OWASP ASVS v4.0.3 – V4: Access Control](https://cheatsheetseries.owasp.org/IndexASVS.html#v4-access-control)

# Criptografía rota

## Propósito

Establecer convenciones técnicas para el uso correcto de mecanismos criptográficos en el desarrollo de software del sistema SIGIC, con el fin de prevenir fallos que expongan datos sensibles a accesos no autorizados.  
La criptografía rota o mal implementada ocurre cuando se utilizan algoritmos obsoletos, claves débiles, configuraciones incorrectas o no se aplica cifrado cuando es necesario. Este es el segundo riesgo más crítico del OWASP Top 10 y uno de los más comunes en plataformas que manejan datos de autenticación, tokens, y archivos geoespaciales sensibles.

## Convenciones generales

- **Cifrado obligatorio para datos sensibles**  
  Todo dato que involucre autenticación, información personal o geoespacial crítica debe cifrarse en tránsito y en reposo.  
  Se debe utilizar TLS 1.2 o superior para todas las comunicaciones, internas y externas.

- **Uso de algoritmos criptográficos seguros**  
  Están permitidos únicamente algoritmos con estándares actualizados: AES-256, RSA-2048, SHA-256 o superior.  
  Queda prohibido el uso de algoritmos obsoletos como MD5, SHA-1, RC4.

- **Gestión segura de claves**  
  Las claves criptográficas no deben almacenarse en código fuente, archivos planos ni sistemas de control de versiones.  
  Deben utilizarse mecanismos como variables de entorno seguras, servicios de vault (HashiCorp, AWS KMS, Google Secret Manager, Github Secret Manager, etc.) o mecanismos cifrados propios del entorno.

- **Hashing seguro para contraseñas**  
  Las contraseñas deben almacenarse con algoritmos de hashing diseñados para este fin, como: bcrypt, scrypt o argon2 con sal aleatoria por usuario.  
  No se permite almacenar contraseñas en texto plano bajo ninguna circunstancia.

- **Validación de integridad**  
  Los datos que se almacenan o transmiten deben incluir mecanismos de verificación de integridad (ej. HMAC) para detectar alteraciones.

## Ejemplos representativos

- El servicio que recibe capas subidas por el usuario debe cifrar el archivo si contiene información clasificada o sensible, como rutas operativas.  
- Una contraseña enviada por formulario debe ser hasheada en el servidor utilizando bcrypt y comparada con el hash almacenado.  
- Las credenciales para servicios externos (como acceso a un WMS autenticado) deben almacenarse cifradas y no estar en el código fuente ni en archivos .env expuestos.  
- El frontend de SIGIC debe forzar el uso de HTTPS en todas las rutas y rechazar contenido mixto (HTTP dentro de HTTPS).

## Aplicabilidad

Estas convenciones son de cumplimiento obligatorio en cualquier componente del SIGIC que:  
- Maneje autenticación o sesiones de usuario.  
- Almacene o transmita datos personales o geoespaciales de carácter sensible.  
- Interactúe con servicios externos que requieran claves, certificados o tokens de acceso.  
- Implemente almacenamiento persistente (bases de datos, archivos, almacenamiento en nube).

## Referencias normativas

- [OWASP Top 10 – A02 ](https://owasp.org/Top10/A02_2021-Cryptographic_Failures/) 
- [Cryptographic Storage Cheat Sheet ](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html) 
- [Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

# Fallas en la validación de entradas

## Propósito

Establecer convenciones de seguridad para la validación adecuada de entradas en componentes de software del proyecto SIGIC, con el objetivo de prevenir ataque comunes como inyecciones, ejecución de comandos, o manipulación de datos a través de formularios, parámetros URL, archivos cargados o APIs.  
El riesgo de falla en la validación es uno de los más comunes en aplicaciones web, y está listado como la tercera vulnerabilidad crítica del OWASP Top 10. Su impacto es particularmente alto cuando se combinan con servicio de almacenamiento, ejecución de comando o acceso a bases de datos.

## Convenciones generales

- **Validación explícita en backend**  
  Todas las entradas deben validarse en el servidor antes de ser procesadas, sin depender de la validación realizada en el frontend.

- **Uso de listas blancas**  
  Siempre que sea posible, se deben utilizar listas blancas de formatos y valores permitidos (tipos, rangos, extensiones, etc.).  
  Cualquier entrada que no cumpla con los criterios definidos debe ser rechazada.

- **Rechazo activo ante validaciones fallidas**  
  Si la entrada no pasa la validación, el sistema debe rechazar la solicitud con un error claro y evitar procesar la información.

- **Evitar evaluaciones inseguras**  
  No deben utilizarse funciones que interpreten entradas del usuario como código (por ejemplo: eval(), exec(), o construcción dinámica de consultas).

- **Validación estructural de archivos**  
  En funcionalidades que permiten subir archivos (como capas geográficas), se debe validar:  
  - Tipo MIME  
  - Extensión  
  - Tamaño máximo  
  - Estructura del archivo (por ejemplo, que sea un .geojson válido)

- **Codificación de salida**  
  Todo dato proveniente del usuario que se muestre en la interfaz debe ser codificado adecuadamente según el contexto (HTML, JavaScript, URL, etc.).

## Ejemplos representativos (no restrictivos)

- En una API que recibe un parámetro tipoCapa, el backend debe validar que solo se aceptan valores como "raster" o "vector", y rechazar cualquier otro.  
- Un formulario que permite subir archivos .shp debe rechazar extensiones .exe, .zip u otras no previstas.  
- En la interfaz de consulta de mapas, si se inserta un valor en un campo de búsqueda, ese valor debe ser sanitizado antes de insertarlo en una consulta SQL o enviada a una API.  
- Si se reciben coordenadas geográficas, validar que estén dentro de los rangos válidos (lat: -90 a 90, lon: -180 a 180) y sean números reales.

## Aplicabilidad

Estas convenciones aplican a todas las entradas controladas por el usuario, incluyendo:  
- Formularios en interfaces web o móviles.  
- Parámetros en URL (GET, POST, PATCH...).  
- Archivos subidos por el usuario.  
- Datos transmitidos vía API REST o mensajería.  
- Parámetros recibidos desde integraciones de sistemas externos.

## Referencias normativas

- [OWASP Top 10 – A03](https://owasp.org/Top10/es/A03_2021-Injection/)
- [Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)

# Fallos de configuración de seguridad

## Propósito

Establecer convenciones para evitar configuraciones inseguras en aplicaciones, servicios, servidores y entornos técnicos utilizados en el sistema SIGIC.  
Un fallo en la configuración puede dejar componentes expuestos, habilitar accesos innecesarios o permitir el uso de parámetros inseguros por omisión.  
El riesgo de fallos de configuración de seguridad figura como uno de los más frecuentes en el OWASP Top 10, ya que muchas veces no se debe a errores de desarrollo, sino a omisiones o descuidos al desplegar o mantener el entorno.

## Convenciones generales

- **Desactivar componentes no utilizados**  
  Todo servicio, endpoint o módulo que no sea requerido debe estar deshabilitado, especialmente en producción.

- **Eliminar configuraciones por defecto**  
  No se deben conservar nombres de usuario, contraseñas, rutas o claves predeterminadas proporcionadas por frameworks o bases de datos.

- **Ambientes correctamente aislados**  
  Deben existir entornos diferenciados para desarrollo, pruebas y producción.  
  Está prohibido utilizar bases de datos o APIs reales en ambientes de prueba o demo.

- **Deshabilitar modo debug en producción**  
  Ningún entorno productivo debe tener habilitado `debug=true`, trazas de error detalladas o archivos de log accesibles públicamente.

- **Cabeceras de seguridad activas**  
  El servidor debe enviar cabeceras HTTP que protejan contra ataques comunes, como:  
  - `X-Content-Type-Options: nosniff`  
  - `X-Frame-Options: DENY`  
  - `Content-Security-Policy`  
  - `Strict-Transport-Security`

- **Gestión segura de errores**  
  Los mensajes de error expuestos al usuario deben ser genéricos.  
  Los errores técnicos deben registrarse en un log interno, no mostrarse por pantalla.

- **Verificación de configuraciones automatizada**  
  Deben usarse herramientas que verifiquen archivos de configuración de forma continua (CI/CD), incluyendo:  
  - Variables de entorno  
  - Permisos de archivos  
  - Configuración de contenedores, servicios web, puertos abiertos, etc.

## Ejemplos representativos (no restrictivos)

- En un despliegue de SIGIC, el entorno productivo no debe permitir acceso al `/admin/db/` o a interfaces de administración de base de datos como phpMyAdmin, Mongo Express, etc.  
- En un contenedor Docker, se deben eliminar herramientas de desarrollo antes del build final (curl, vim, wget, etc.).  
- Las rutas a archivos `.env`, `.log`, `.bak`, etc. deben estar protegidas mediante configuración del servidor web o proxy inverso.  
- Un mensaje de error como `“SELECT * FROM usuarios WHERE correo = …”` en pantalla puede revelar detalles internos; debe reemplazarse por `"Ocurrió un error, por favor intente más tarde"`.  
  Además, este tipo de errores deben registrarse en algún sistema de bitácora que permita la trazabilidad y seguimiento de los errores para corregirlos.

## Aplicabilidad

Estas convenciones aplican a todos los elementos de infraestructura y servicios del sistema SIGIC, incluyendo:  
- Aplicaciones web, móviles y backend.  
- Servidores web (Nginx, Apache, etc.).  
- Contenedores (Docker, Kubernetes).  
- Bases de datos y servicios conectados.  
- Configuraciones de archivos, variables de entorno y pipelines CI/CD.

## Referencias Normativas

- [OWASP Top 10 – A05](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)  
- [Server Security Configuration Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)  
- [Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)

# Vulnerabilidades de componentes

## Propósito

Establecer convenciones que prevengan el uso de bibliotecas, frameworks, plugins o componentes de software con vulnerabilidades conocidas dentro del sistema SIGIC.  
Este tipo de riesgo corresponde al punto A06 del OWASP Top 10 y representa una de las causas más frecuentes de fallos de seguridad en proyectos modernos, dado que la mayoría de las aplicaciones dependen de componentes desarrollados por terceros.

## Convenciones generales

- **Mantener un inventario actualizado de componentes**  
  Cada módulo del sistema debe tener documentadas sus dependencias externas (librerías, plugins, paquetes, etc.) y sus versiones.

- **Preferir fuentes oficiales y versiones estables**  
  Todas las dependencias deben obtenerse desde repositorios oficiales y con versiones auditadas.  
  No se deben usar versiones beta, abandonadas o sin mantenimiento activo.

- **Monitorear vulnerabilidades conocidas**  
  Se deben utilizar herramientas automáticas de análisis de componentes (SCA – Software Composition Analysis) para detectar versiones afectadas por vulnerabilidades públicas (CVE).

- **Política de actualización periódica**  
  Debe establecerse un ciclo regular para revisar y actualizar dependencias, con pruebas que validen compatibilidad y seguridad.

- **Evitar dependencias transitivas innecesarias**  
  Al agregar nuevas librerías, se debe evaluar el impacto de sus dependencias secundarias para evitar carga o exposición innecesaria.

- **Revisar componentes binarios o externos antes de su uso**  
  Cualquier componente que no esté disponible como código abierto (por ejemplo, librerías DLL, .so, archivos JAR privados) debe ser auditado previamente.

## Ejemplos representativos (no restrictivos)

- El frontend del SIGIC no debe utilizar versiones de Leaflet o OpenLayers que tengan vulnerabilidades conocidas (CVEs) sin parchear. Las versiones deben seleccionarse con base en su historial de seguridad, no únicamente por compatibilidad.  
- En un backend desarrollado con Node.js, el uso de paquetes como lodash, moment, entre otros, debe revisarse mediante herramientas como `npm audit`, `Snyk` o `OWASP Dependency-Check`.  
- En proyectos Java, deben aplicarse reglas de exclusión a librerías obsoletas o vulnerables que lleguen como dependencias transitivas en archivos `pom.xml` (Maven).  
- Si se utiliza un componente GIS compilado por terceros, debe solicitarse evidencia de su mantenimiento activo y su compatibilidad con entornos seguros.

## Aplicabilidad

Estas convenciones aplican a cualquier componente software que no sea desarrollado internamente, incluyendo:  
- Librerías en frontend y backend.  
- Plugins de terceros.  
- Frameworks web o GIS.  
- SDKs de servicios externos (mapas, autenticación, notificaciones, etc.).  
- Dependencias de compilación o de ejecución.

## Referencias Normativas

- [OWASP Top 10 – A06](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/)  
- [OWASP Dependency-Check](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)  
- [Component Analysis Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

# Fallas de autenticación

## Propósito

Definir las convenciones mínimas que deben seguirse para implementar mecanismos de autenticación seguros en los componentes del sistema SIGIC. Este control busca prevenir accesos indebidos, suplantación de identidad, ataques por fuerza bruta y otras formas de compromiso relacionadas con la gestión de credenciales.  

Las fallas de autenticación figuran como una de las vulnerabilidades más graves en el OWASP Top 10, dado que su explotación puede conducir al acceso total al sistema o a cuentas con privilegios elevados.

## Convenciones generales

- **Autenticación obligatoria para servicios protegidos**  
  Toda funcionalidad que exponga datos sensibles, acceso a capas o configuración del sistema debe requerir autenticación previa.

- **Validación robusta de credenciales**  
  Las contraseñas deben:  
  - Tener una longitud mínima de al menos 10 caracteres.  
  - Usar hash seguro con algoritmos como bcrypt, argon2 o equivalentes.  
  - Incluir políticas de complejidad y renovación periódica.

- **Bloqueo ante intentos fallidos**  
  Deben establecerse límites para intentos fallidos de inicio de sesión por usuario o dirección IP, aplicando bloqueos temporales o desafíos adicionales.

- **Autenticación multifactor (MFA)**  
  Para cuentas con privilegios elevados (como administradores o operadores de seguridad), se debe requerir MFA mediante código temporal (TOTP), token físico o autenticador.

- **Protección contra enumeración de usuarios**  
  Las respuestas del sistema ante errores de inicio de sesión no deben indicar si el usuario existe o no.

- **Seguridad en la gestión de sesiones**  
  Las sesiones deben:  
  - Usar tokens con espiración controlada.  
  - Regenerarse al iniciar sesión.  
  - Invalidarse correctamente al cerrar sesión o al cambiar las credenciales.

- **Almacenamiento seguro de credenciales**  
  Las contraseñas y claves nunca deben almacenarse en texto plano, en archivos expuestos ni transmitirse sin cifrado (es obligatorio el uso de TLS).

## Ejemplos representativos (no restrictivos)

- Una API `/admin/usuarios` no debe aceptar solicitudes sin un token de autenticación válido y vigente.  
- Si un usuario del SIGIC introduce su correo y contraseña incorrectamente, el mensaje de error debe ser genérico: “Credenciales inválidas”.  
- Después de cinco intentos fallidos de inicio de sesión, la cuenta debe bloquearse temporalmente por al menos 15 minutos.  
- Un operador con acceso a capas clasificadas debe autenticarse con usuario, contraseña y un código temporal de segundo factor.  
- Las contraseñas de los usuarios deben almacenarse usando bcrypt, con una sal única y un coste computacional ajustado.

## Aplicabilidad

Estas convenciones aplican a todos los puntos del sistema que requieran autenticación de usuarios, incluyendo:  
- Interfaces web y móviles del SIGIC.  
- APIs internas o públicas.  
- Módulos de administración, monitoreo y visualización de datos.  
- Servicios de autenticación federada, si se utilizan (por ejemplo: SSO, OAuth).

## Referencias Normativas

- [OWASP Top 10 – A07](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/)  
- [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)  
- [Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)


# Logging y monitoreo insuficientes

## Propósito

Establecer convenciones para asegurar una correcta generación de registros (logs) y el monitoreo activo de eventos relevantes en el sistema SIGIC, con el objetivo de detectar, investigar y responder a incidentes de seguridad de forma oportuna.  
La ausencia de un registro adecuado o de monitoreo en tiempo real dificulta la identificación de comportamientos anómalos o ataques en curso, y es una causa común de demoras en la respuesta ante incidentes. Este riesgo está clasificado como uno de los más críticos según el OWASP Top 10.

## Convenciones generales

- **Registro obligatorio de eventos clave**  
  Deben registrarse todos los eventos relacionados con seguridad, incluyendo:  
  - Inicio y cierre de sesión  
  - Cambios de contraseña  
  - Acceso a capas clasificadas o datos sensibles  
  - Cambios de rol o privilegios  
  - Acciones administrativas o masivas

- **Protección e integridad de los logs**  
  Los archivos o bases de datos de log no deben ser accesibles públicamente.  
  Se debe implementar control de acceso a los registros y mecanismos de verificación de integridad (como firmas digitales o hash) en entornos críticos.

- **No registrar información sensible**  
  Los logs no deben contener contraseñas, tokens, claves de API o datos personales en texto claro.  
  Cualquier dato sensible debe ser anonimizado o enmascarado antes de ser registrado.

- **Monitoreo en tiempo real**  
  El sistema debe contar con herramientas que permitan monitorear eventos en tiempo real y generar alertas ante comportamientos sospechosos, como múltiples intentos fallidos, accesos fuera de horario o desde ubicaciones inusuales.

- **Retención y auditoría**  
  Los registros deben conservarse durante un periodo mínimo establecido por el área de cumplimiento o seguridad (por ejemplo, 6 meses o más).  
  Se debe facilitar su revisión ante auditorías internas o externas.

## Ejemplos representativos (no restrictivos)

- Si un usuario accede a una capa marcada como “infraestructura crítica”, el evento debe registrarse incluyendo: usuario, fecha y hora, IP de origen y tipo de acción realizada.  
- Un intento de autenticación fallido más de cinco veces en un periodo de 10 minutos debe generar una entrada en el log y una alerta para revisión manual.  
- Si un operador cambia el rol de otro usuario, debe registrarse la acción incluyendo el identificador del operador, el usuario afectado y tanto el rol anterior como el nuevo.  
- Ningún log debe incluir contenido como:  
```
plaintext
POST /login {"usuario": "admin", "password": "123456"}
```
## Aplicabilidad

Estas convenciones aplican a todos los módulos, servicios y aplicaciones del sistema SIGIC, incluyendo:  
- Autenticación y control de acceso  
- Administración de usuarios y privilegios  
- Consulta, edición o exportación de capas geoespaciales  
- Actividades de administración del sistema o uso de APIs internas y externas

## Referencias Normativas

- [OWASP Top 10 – A09 ](https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/) 
- [Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)  
- [Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)

# Seguridad en datos geoespaciales

## Propósito

Establecer convenciones técnicas para proteger los datos geoespaciales procesados, almacenados o visualizados dentro del sistema SIGIC, reconociendo su valor estratégico y su potencial sensibilidad.  
La información de localización puede revelar patrones operativos, activos críticos o actividades institucionales, por lo que debe ser tratada con medidas de seguridad equivalentes a las de cualquier dato clasificado o personal.

## Convenciones generales

- **Clasificación de capas geoespaciales**  
  Toda capa o conjunto de datos geográficos debe contar con una clasificación que determine su nivel de sensibilidad:  
  - Pública: accesible sin autenticación.  
  - Restringida: requiere autenticación básica.  
  - Confidencial: acceso limitado a roles específicos.

- **Control de acceso por roles**  
  La visualización, descarga o edición de capas debe estar condicionada al rol del usuario.  
  No se debe exponer el listado completo de capas a usuarios no autorizados.

- **Registro de acceso a capas sensibles**  
  Todo acceso a capas clasificadas como “confidencial” debe quedar registrado en logs seguros, incluyendo:  
  - Usuario  
  - Fecha y hora  
  - IP de origen  
  - Tipo de acción realizada (visualización, descarga, edición)

- **Cifrado en tránsito y en reposo**  
  Los datos geoespaciales deben transmitirse utilizando TLS.  
  Cuando se almacenen capas sensibles en archivos o bases de datos, deben cifrarse con algoritmos seguros (por ejemplo, AES-256).

- **Validación de servicios de terceros**  
  Antes de integrar servicios WMS, WFS u otros externos, debe verificarse que:  
  - Soporten canales cifrados (TLS)  
  - No transmitan datos sensibles sin control  
  - Sean compatibles con las políticas de seguridad del SIGIC

- **Anonimización o generalización cuando aplique**  
  Cuando se publique información geográfica para uso público, deben aplicarse técnicas de anonimización o agregación que reduzcan el riesgo de identificación individual o exposición de ubicaciones críticas.

## Ejemplos representativos (no restrictivos)

- Una capa de infraestructura estratégica (subestaciones, centros de mando) debe estar cifrada en la base de datos, no mostrarse en entornos públicos y solo ser accesible a usuarios con rol técnico autorizado.  
- Un servicio WMS de ubicación de vehículos en tiempo real no debe ser consumido desde el frontend sin autenticación ni límite de consultas.  
- Si una capa de ubicaciones es exportada para análisis externo, se deben remover atributos que identifiquen instalaciones sensibles o personal operativo.  
- Las solicitudes para visualizar capas restringidas deben ir acompañadas de un token JWT o sesión válida, y ser validadas en cada carga.

## Aplicabilidad

Estas convenciones son obligatorias para todos los módulos del sistema SIGIC que:  
- Visualicen, almacenen o publiquen información geográfica.  
- Integren servicios de datos espaciales (WMS, WFS, GeoJSON, shapefiles, etc.).  
- Generen reportes basados en localización, rutas, infraestructura o territorio.  
- Expongan capas a usuarios finales, operadores, instituciones o público general.

## Referencias normativas

- [OWASP ASVS – V10: Data Protection  ](https://owasp.org/www-project-application-security-verification-standard/#v10-data-protection-requirements)
- [ISO 19115 (Metadatos geoespaciales)](https://www.iso.org/standard/53798.html)  
- [OGC Guidelines](https://www.ogc.org/standards/)

# Seguridad en APIs y servicios web

## Propósito

Establecer convenciones técnicas para asegurar la correcta implementación, exposición y consumo de APIs y servicios web en el sistema SIGIC, garantizando la confidencialidad, integridad y disponibilidad de los datos y servicios.

## Convenciones generales

- **Autenticación obligatoria**  
  Todas las APIs deben requerir autenticación, excepto aquellas explícitamente clasificadas como públicas.  
  Se debe emplear autenticación por tokens seguros (JWT, OAuth 2.0) con expiración y renovación controladas.

- **Autorización por endpoint**  
  Cada endpoint debe verificar si el usuario autenticado tiene permisos para la acción solicitada, independientemente del rol global.

- **Validación de entrada y salida**  
  Todos los datos recibidos por las APIs deben ser validados según tipo, formato y reglas de negocio.  
  Las respuestas no deben incluir más datos de los necesarios (principio de exposición mínima).

- **Gestión segura de errores**  
  Las respuestas ante errores deben ser genéricas y no revelar detalles del sistema (rutas, estructuras internas, tecnologías).

- **Uso de HTTPS**  
  Todos los servicios expuestos deben operar sobre TLS 1.2 o superior. Las solicitudes por HTTP deben dirigirse a HTTPS o rechazarse.

- **Versionado y documentación controlada**  
  Las APIs deben estar versionadas y documentadas solo en entornos internos o autenticados, especialmente si exponen información sensible.

- **Desactivación de endpoints no utilizados**  
  Todo endpoint obsoleto, de prueba o incompleto debe ser eliminado o desactivado antes del despliegue a producción.

## Ejemplos representativos (no restrictivos)

- Un endpoint como `/api/layers/export` debe validar si el usuario tiene permiso sobre la capa específica antes de permitir la descarga, incluso si ya ha sido autenticado.  
- Las APIs deben rechazar cualquier solicitud que no incluya un token válido, devolviendo una respuesta `401 Unauthorized` sin exponer la estructura interna del sistema.  
- Si una API devuelve resultados que contienen atributos geográficos sensibles, debe limitar la cantidad de datos por consulta y registrar cada solicitud realizada.  
- En caso de un error interno (por ejemplo, un fallo en la base de datos), la API debe responder con un mensaje genérico como: “Ocurrió un error. Intente más tarde.”

## Aplicabilidad

Estas convenciones aplican a todos los servicios y APIs del sistema SIGIC, incluyendo:  
- APIs REST internas o públicas  
- Microservicios que gestionan datos geoespaciales o procesos de autenticación  
- Servicios de consulta, visualización, exportación o edición de datos  
- Integraciones con plataformas externas, tanto entrantes como salientes

## Referencias normativas

- [OWASP ASVS – V12: API Security](https://owasp.org/www-project-application-security-verification-standard/#v12-api-and-web-service-security)  
- [REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)  
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)

# Seguridad en el ciclo de vida del software
## Propósito

Establecer convenciones para integrar la seguridad de manera continua en todas las fases del ciclo de vida del software dentro del proyecto SIGIC, desde el análisis inicial hasta la operación y mantenimiento.  
El enfoque de seguridad debe trascender el desarrollo puntual y abarcar prácticas sostenidas de revisión, pruebas, documentación y mejora continua. La falta de controles en alguna etapa puede comprometer la seguridad de todo el sistema, incluso si el código cumple con estándares técnicos.

## Convenciones generales por fase

- **Análisis y diseño**  
  - Incluir requisitos de seguridad en la definición funcional y técnica de cada módulo.  
  - Realizar análisis de amenazas (threat modeling) en funcionalidades críticas o con exposición externa.  
  - Establecer criterios de control de acceso, validación de datos y trazabilidad desde el inicio.

- **Desarrollo**  
  - Usar guías de codificación segura.  
  - Evitar prácticas inseguras como SQL dinámico, uso de `eval`, almacenamiento de credenciales en logs, entre otros.  
  - Reutilizar funciones seguras y centralizadas para autenticación, cifrado y validación.

- **Revisión de código**  
  - Aplicar revisiones de seguridad en solicitudes de integración (pull/merge requests), utilizando listas de verificación basadas en OWASP.  
  - Revisar especialmente los cambios en endpoints, manejo de datos sensibles, autenticación y lógica de acceso.

- **Pruebas**  
  - Incluir pruebas de seguridad automatizadas en el pipeline de integración continua (CI/CD), como:  
    - SAST (análisis estático de código)  
    - DAST (análisis dinámico en entornos de staging)  
    - SCA (análisis de dependencias)  
  - Ejecutar pruebas de regresión para funcionalidades críticas tras cambios importantes.  
  - Realizar pruebas de penetración en versiones candidatas a producción.

- **Despliegue y operación**  
  - Validar las configuraciones de seguridad antes de cada despliegue.  
  - Registrar cambios relevantes en infraestructura, variables y accesos.  
  - Asegurar que los entornos productivos estén aislados, monitoreados y con medidas de hardening aplicadas.

- **Mantenimiento y mejora continua**  
  - Mantener actualizaciones regulares del sistema, dependencias y parches de seguridad.  
  - Gestionar cambios con trazabilidad y control de versiones.  
  - Revisar hallazgos de escaneos de seguridad y priorizar su corrección según criticidad.

## Ejemplos representativos (no restrictivos)

- Antes de desplegar una nueva funcionalidad de exportación de capas, se debe validar que el endpoint esté autenticado, restringido por rol, y que no exponga datos confidenciales.  
- Al detectar una vulnerabilidad en una dependencia utilizada por el backend, se debe actualizar la versión afectada, probar la compatibilidad y documentar el cambio en el historial del proyecto.  
- Toda subida de código a la rama principal debe pasar por revisiones automáticas de SAST y validaciones manuales del equipo técnico.  
- En cada ciclo trimestral, se debe ejecutar una revisión general del cumplimiento de este estándar y actualizar las prácticas conforme evolucionen los riesgos.

## Aplicabilidad

Estas convenciones aplican a todos los procesos técnicos del sistema SIGIC, tanto internos como de terceros, incluyendo:  
- Nuevos desarrollos o mantenimientos  
- Integraciones de proveedores externos  
- Despliegues a ambientes controlados o productivos  
- Procesos de control de calidad, testing, seguridad y documentación

## Referencias normativas

- [OWASP ASVS – V13: SDLC ](https://owasp.org/www-project-application-security-verification-standard/#v13-software-development-lifecycle-sdl-requirements) 
- [Secure Coding Practices Checklist](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_Practices_Checklist.html)  
- [Code Review Guide](https://owasp.org/www-project-code-review-guide/)
