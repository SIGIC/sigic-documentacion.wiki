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

* [Diseño seguro](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Guia-de-criterios-de-seguridad/Dise%C3%B1o-seguro)  
* [Control de acceso quebrantado](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Guia-de-criterios-de-seguridad/Control-de-acceso-quebrantado)  
* [Criptografía rota](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Guia-de-criterios-de-seguridad/Criptograf%C3%ADa-rota)  
* [Fallas en la validación de entradas](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Guia-de-criterios-de-seguridad/Fallas-en-la-validaci%C3%B3n-de-entradas)  
* [Fallos de configuración de seguridad](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Guia-de-criterios-de-seguridad/Fallos-de-configuraci%C3%B3n-de-seguridad)  
* [Vulnerabilidades de componentes](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Guia-de-criterios-de-seguridad/Vulnerabilidades-de-componentes)  
* [Fallas de autenticación](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Guia-de-criterios-de-seguridad/Fallas-de-autenticaci%C3%B3n)  
* [Logging y monitoreo insuficientes](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Guia-de-criterios-de-seguridad/Logging-y-monitoreo-insuficientes)  
* [Seguridad en datos geoespaciales](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Guia-de-criterios-de-seguridad/Seguridad-en-datos-geoespaciales)  
* [Seguridad en APIs y servicios web](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Guia-de-criterios-de-seguridad/Seguridad-en-APIs-y-servicios-web)  
* [Seguridad en el ciclo de vida del software](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Guia-de-criterios-de-seguridad/Seguridad-en-el-ciclo-de-vida-del-software)  
