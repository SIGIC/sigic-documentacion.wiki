## Objetivo
Establecer un conjunto de lineamientos que permitan unificar criterios en la escritura y estructuración del código, con el propósito de minimizar errores e inconsistencias, y de facilitar su comprensión, mantenimiento y continuidad técnica a lo largo del ciclo de vida del proyecto.


## Contexto

El proyecto **SIGIC** se encuentra en una fase inicial de diseño e implementación, con un equipo técnico que estará conformado por diversos perfiles trabajando en paralelo sobre distintos componentes del sistema. Esta configuración exige establecer desde el principio criterios claros de codificación, incluso antes de que se definan los lenguajes o frameworks a utilizar.

El entorno del proyecto se regirá por el marco ágil Scrum, lo cual implica ciclos de trabajo cortos, tareas distribuidas, revisión continua del código y la posible rotación o incorporación de nuevos integrantes. Sin un estándar común, estos factores pueden derivar en inconsistencias técnicas, acumulación de problemas en el código y dificultades en el mantenimiento del sistema.

Por ello, se plantea un estándar básico de codificación transversal, orientado a establecer reglas generales y buenas prácticas que puedan aplicarse desde el primer sprint, independientemente del lenguaje de programación. 

## Definiciones

| **Término** | **Definición** |
|-------------|----------------|
| **SIGIC** | Sistema Integral de Gestión de Información Científica |
| **Convención** | Acuerdo técnico interno para mantener coherencia en el código. |
| **Guía de estilo** | Conjunto formal de reglas de codificación por lenguaje. |
| **Estándar** | Documento técnico que define lineamientos del proyecto. |
| **Paradigma** | Modelo de programación (orientado a objetos, funcional, etc.). |
| **Identificador** | Nombre asignado a una entidad del código (variable, función, clase, etc.). |
| **Responsabilidad única** | Convención que asigna una función específica por archivo, clase o módulo. |
| **Docstring** | Comentario estructurado que documenta clases, funciones o módulos. |
| **Modularidad** | División del código en componentes independientes y reutilizables. |

---
# Buenas prácticas de codificación

<div align="justify">

## Propósito

Establecer principios técnicos de diseño seguro aplicables al desarrollo de aplicaciones dentro del sistema SIGIC, con el fin de incorporar la seguridad desde las etapas iniciales del ciclo de vida del software y reducir la exposición a riesgos estructurales.

## Convenciones generales

- **Principio de mínimo privilegio**  
  Todo componente, usuario o servicio debe operar con el nivel mínimo de acceso necesario para cumplir su función.

- **Defensa en profundidad**  
  La arquitectura debe contemplar múltiples capas de control (autenticación, validación, cifrado, monitoreo) de modo que un fallo no comprometa el sistema completo.

- **Separación de responsabilidades**  
  Las funciones críticas deben estar desacopladas: por ejemplo, la lógica de autenticación, procesamiento de datos y acceso a mapas deben estar en módulos distintos.

- **Definición anticipada de requisitos de seguridad**  
  Los requerimientos de seguridad deben identificarse junto con los funcionales, no añadirse de forma reactiva. Esto incluye definir controles para datos sensibles, flujos de autenticación y almacenamiento.

- **Modelado de amenazas**  
  Debe realizarse un análisis de amenazas en etapas tempranas del diseño, al menos en funcionalidades que:  
  - Exponen datos sensibles o geoespaciales.  
  - Interactúan con sistemas externos.  
  - Incluyen funciones administrativas o de alto privilegio.

- **Aislamiento de componentes críticos**  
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

- [OWASP ASVS v4.0.3 – Sección V1: Architecture, Design & Threat Modeling ](https://cheatsheetseries.owasp.org/IndexASVS.html#v1-architecture-design-and-threat-modeling-requirements) 
- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)

</div>

# Comentarios en el código

<div align="justify">
Esta sección presenta una serie de convenciones sugeridas sobre el uso de comentarios en el código fuente del proyecto SIGIC.

> :warning: **IMPORTANTE**\
> Estas convenciones deben aplicarse siempre que sean compatibles con el lenguaje utilizado, y deben alinearse con lo establecido en la guía de estilo oficial del lenguaje y el equipo, la cual tiene carácter obligatorio dentro del proyecto.

---

## Propósito

Los comentarios en el código deben complementar la comprensión del lector, documentando únicamente lo necesario, evitando redundancias o malas prácticas.

---

## Convenciones

### Comentario pertinente

El código bien escrito se explica por sí mismo. Comenta solo para agregar contexto, aclarar decisiones, justificar excepciones o describir comportamientos no evidentes.

### Lenguaje técnico

Comentarios preferentemente en inglés técnico, o en español técnico consistente, según el acuerdo del equipo. No mezclar idiomas dentro del mismo archivo.

### Comentar el "por qué", no el "qué"

**Ejemplo correcto:**

```javascript
// Se fuerza el valor para evitar un bug de la librería X en producción
```

**Incorrecto:**

```javascript
// Asigna el valor de X a Y
x = Y
```

### Comentarios confiables

Todo comentario debe ser veraz, actual y útil. Si cambia el código, se debe actualizar el comentario.

### Código limpio

El código viejo, comentado como "por si acaso", debe eliminarse del repositorio.

## Comentarios de documentación técnica (docstrings)

Toda función pública, clase, o módulo debe incluir un bloque de documentación al inicio. Debe indicar claramente:

* Qué hace.
* Qué parámetros recibe.
* Qué devuelve (si aplica).
* Excepciones o efectos secundarios importantes.

> El formato exacto dependerá del lenguaje, pero la estructura y el contenido serán consistentes durante todas las fases de desarrollo de SIGIC y en caso de requerir ajustes deben aplicarse para una uniformidad.

---

## Errores comunes

| Ejemplo | Motivo de rechazo |
|---------|-------------------|
| `// incrementa X` | Comentario redundante; no aporta información adicional al código. |
| `// Código de respaldo ↓↓↓↓` | El código comentado debe eliminarse del repositorio para evitar confusión. |
| Bug sin rastreo asociado | Todo comentario relacionado con errores debe incluir referencia a un ticket, TODO, FIXME o mecanismo de seguimiento. |

---

## Ejemplos

### Tipos de comentarios permitidos

| Tipo | Descripción |
|------|-------------|
| Comentarios de bloque | Explican secciones o conceptos más amplios del código. |
| Comentarios de línea | Útiles para aclaraciones puntuales sobre una instrucción específica. |
| Comentarios de encabezado | Describen el propósito de un archivo, clase o función pública. |
| Comentarios TODO / FIXME | Marcadores útiles para mejoras o problemas conocidos. |

### Ejemplos correctos

**JavaScript**

```javascript
// Este método agrupa los documentos por categoría definida por el usuario


function groupByUserCategory() { ... }
```

**Python**

```python
# FIXME: Esta solución es temporal hasta que se actualice la API del proveedor
```

**Java**

```java
/**


 * Exporta un reporte PDF basado en los datos de usuario.
 * TODO: agregar opción para exportar también en formato Excel.
 * @param userId Identificador del usuario.
 * @return Archivo PDF generado.
 */
public File exportUserReport(String userId) { ... }
```

---

## Aplicación conforme al lenguaje

Las guías de estilo del lenguaje definirán el estilo de comentarios (uso de `//`, `#`, `/* */`, `""" """`, `/** */`), pero las reglas semánticas anteriores deben mantenerse sin excepción.

> Todos los comentarios de las  **[Guías oficiales de estilo](http://gitlab.geoint.mx/aaguirre99/gsuit-centrogeo/wikis/Gu%C3%ADas-oficiales-de-estilo)** forman parte del estándar de calidad del código de SIGIC y estarán sujetos a revisión. Comentarios incorrectos, desactualizados o innecesarios debe

</div>


