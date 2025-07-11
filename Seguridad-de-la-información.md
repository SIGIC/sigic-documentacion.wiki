

<div align="justify">

# Seguridad de la Información en el Proyecto SIGIC

Su objetivo es guiar el desarrollo seguro de sistemas y aplicaciones, siguiendo lineamientos establecidos que ayudan a mitigar riesgos y garantizar la **confidencialidad, integridad y disponibilidad** de la información.

La seguridad de la información es un aspecto crítico en el desarrollo y mantenimiento de sistemas. Con el aumento de ciberamenazas y ataques sofisticados, es fundamental seguir estándares reconocidos y buenas prácticas para proteger datos, infraestructura y usuarios.

## Estándares y Marcos de Seguridad

A continuación, se presentan algunos de los estándares más relevantes en la industria para la gestión de riesgos y el aseguramiento de la información:

- **ISO/IEC 27001**: Estándar internacional para sistemas de gestión de seguridad de la información (SGSI).
- **NIST Cybersecurity Framework**: Guía basada en estándares para mejorar la ciberseguridad.
- **OWASP**: Proyecto colaborativo centrado en la seguridad de aplicaciones web.

## Proyecto OWASP

El proyecto OWASP (Open Web Application Security Project) es una comunidad reconocida que provee recursos y herramientas para identificar y mitigar vulnerabilidades. Entre sus aportaciones más destacadas se encuentran:

- **OWASP Top 10**: Riesgos de seguridad más críticos en aplicaciones web.
- **OWASP ASVS (Application Security Verification Standard)**: Marco de verificación de seguridad para aplicaciones.

## Manejo de Identidad y Acceso (IAM)

Incluye principios clave y buenas prácticas en la gestión de identidad y control de acceso:

- Protocolos fundamentales como **OAuth 2.0** y **OpenID Connect**.
- Principios de autenticación y autorización segura.
- Gestión centralizada de usuarios, roles y sesiones.

## Documentación Técnica

A continuación, se presentan recursos técnicos con detalles sobre la implementación de soluciones de identidad y autenticación:

* [Manejo de Identidad, Acceso, Autenticación y Autorización](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/%7BSeguridad%7D/Manejo-de-Identidad,-Acceso,-Autenticaci%C3%B3n-y-Autorizaci%C3%B3n)
* [Servicio de Autenticación y Autorización con Keycloak](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/%7BSeguridad%7D/Servicio-de-Autenticaci%C3%B3n-y-Autorizaci%C3%B3n-con-Keycloak)

---

> :warning: **IMPORTANTE**  
> Esta página está estructurada como punto de entrada principal a la documentación relacionada con la implementación de Keycloak. Mantiene un equilibrio entre accesibilidad e información técnica, lo que facilita su adopción y comprensión tanto para desarrolladores como para administradores de sistemas.

En el contexto del desarrollo de sistemas modernos, la gestión de identidades y accesos (IAM - Identity and Access Management) se ha convertido en un componente esencial para garantizar la seguridad, escalabilidad y gobernanza de las aplicaciones. En este proyecto, se ha optado por implementar **Keycloak** como solución centralizada de manejo de identidad, autenticación y autorización; basada en estándares abiertos ampliamente aceptados como OAuth 2.0, OpenID Connect (OIDC) y SAML 2.0.

## Contexto general

**• Multiplicidad de usuarios y servicios**  
En escenarios donde múltiples aplicaciones comparten un mismo ecosistema, mantener autenticación separada en cada sistema conlleva riesgos como:
- Duplicación de usuarios y contraseñas
- Procesos inconsistentes de inicio de sesión
- Baja trazabilidad de accesos

**• Requisitos de seguridad avanzados**  
- Necesidad de autenticación multifactor (MFA)  
- Protección contra ataques de repetición o token hijacking  
- Auditoría y cumplimiento normativo

**• Escalabilidad y extensibilidad**  
- Integración con distintos tipos de clientes: SPA, apps móviles, backend APIs  
- Delegación de autenticación a servicios externos (Google, LDAP, etc.)  
- Administración centralizada de políticas de acceso

## Alternativas consideradas

| Opción              | Descripción breve                          | Limitaciones clave                           |
|---------------------|--------------------------------------------|----------------------------------------------|
| Autenticación propia | Código personalizado con base de datos local | Difícil de escalar, poca trazabilidad, inseguro |
| Firebase Auth       | Servicio administrado                       | Cerrado, dependiente del ecosistema Google   |
| Auth0               | SaaS de IAM comercial                       | Costoso a gran escala, limitaciones en planes |
| Keycloak            | Open-source, extensible, estándares abiertos | Requiere hosting y administración propios    |

Se concluye que **Keycloak** proporciona un equilibrio adecuado entre flexibilidad, cumplimiento, extensibilidad y costo.

## Estándares y protocolos que soporta Keycloak

Keycloak está alineado con los principales estándares de seguridad:

| Protocolo / Norma        | Descripción técnica                                                   |
|--------------------------|------------------------------------------------------------------------|
| **OAuth 2.0** (RFC 6749) | Delegación de acceso sin compartir credenciales                        |
| **OpenID Connect** (OIDC)| Capa de identidad sobre OAuth2, permite autenticación federada         |
| **JWT** (RFC 7519)       | Tokens firmados y auto-contenidos para validación descentralizada      |
| **PKCE** (RFC 7636)      | Protección contra ataques de interceptación en apps móviles            |
| **TLS 1.2+**             | Canal seguro requerido en todas las comunicaciones                     |
| **NIST 800-63B**         | Cumple requisitos para autenticación digital robusta                   |

## Beneficios de usar Keycloak

**• Seguridad**  
- Tokens firmados con JWT y RSA o ECDSA  
- Control granular de sesiones, políticas de expiración y revocación  
- Auditoría de eventos (inicio/cierre de sesión, intentos fallidos, cambios de datos)

**• Flexibilidad e interoperabilidad**  
- Soporta múltiples métodos de autenticación: username/password, OTP, WebAuthn, federación externa  
- Compatible con cualquier cliente que entienda OAuth2/OIDC  
- Delegación de identidad a LDAP, Active Directory, redes sociales (Google, Facebook, etc.)

**• Administración centralizada**  
- Panel administrativo completo basado en web  
- Configuración de usuarios, roles, grupos y clientes en un solo lugar  
- Separación por realms para ambientes multi-tenant o proyectos separados

**• Open Source y Comunidad**  
- Licencia Apache 2.0  
- Comunidad activa y respaldo de Red Hat  
- Extensible mediante SPI (Service Provider Interfaces)

## Casos de uso que habilita en el proyecto

| Caso de Uso                      | Implementación con Keycloak                      |
|----------------------------------|--------------------------------------------------|
| Login único entre aplicaciones (SSO) | Mediante cookies y redirecciones OIDC       |
| Autenticación en apps móviles    | Usando flujo Authorization Code + PKCE         |
| Acceso a APIs REST seguras       | Verificación de Access Token JWT en backend     |
| Asignación de roles por proyecto | Roles y grupos definidos por realm y cliente    |
| MFA en apps críticas             | Configuración de segundo factor por usuario     |
| Auditoría y trazabilidad         | Consola administrativa + exportación de logs    |

## Costos y mantenimiento

- **Costo de licencia**: $0 (open source)  
- **Requisitos de infraestructura**: contenedor Docker, mínimo 1GB RAM, almacenamiento persistente  
- **Mantenimiento requerido**:  
  - Actualizaciones de seguridad periódicas  
  - Configuración inicial y backup de configuración  
  - Supervisión de logs

## Conclusión

La implementación de **Keycloak** como sistema de autenticación centralizado responde a una necesidad real de estandarizar, asegurar y escalar la gestión de identidades del sistema. Su soporte para estándares abiertos garantiza interoperabilidad y cumplimiento normativo, mientras que su naturaleza open-source permite adaptaciones específicas sin costos adicionales de licenciamiento.

> :warning: **IMPORTANTE**  
> Al adoptar esta herramienta, el proyecto se posiciona con una arquitectura sólida, segura y moderna, preparada para integrar múltiples tipos de aplicaciones y clientes, minimizando riesgos de seguridad y facilitando la administración a largo plazo.

 </div>tración a largo plazo.
