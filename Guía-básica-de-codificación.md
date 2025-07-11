## Objetivo

<div align="justify">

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

</div>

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



## Propósito
Los comentarios en el código deben complementar la comprensión del lector, documentando únicamente lo necesario, evitando redundancias o malas prácticas.

## Convenciones

1. **Comentario pertinente**

     El código bien escrito se explica por sí mismo. Comenta solo para agregar contexto, aclarar decisiones, justificar excepciones o describir                     comportamientos no evidentes.

2. **Lenguaje técnico**

     Comentarios preferentemente en inglés técnico, o en español técnico consistente, según el acuerdo del equipo. No mezclar idiomas dentro del mismo archivo.

     Comentar el "por qué", no el "qué"

**Ejemplo correcto:**

```javascript
// Se fuerza el valor para evitar un bug de la librería X en producción
```

**Incorrecto:**

```javascript
// Asigna el valor de X a Y
x = Y
```

3. **Comentarios confiables**

     Todo comentario debe ser veraz, actual y útil. Si cambia el código, se debe actualizar el comentario.

4. **Código limpio**

     El código viejo, comentado como "por si acaso", debe eliminarse del repositorio.

5. **Comentarios de documentación técnica (docstrings)**

     Toda función pública, clase, o módulo debe incluir un bloque de documentación al inicio. Debe indicar claramente:

      * Qué hace.
      * Qué parámetros recibe.
      * Qué devuelve (si aplica).
      * Excepciones o efectos secundarios importantes.

> El formato exacto dependerá del lenguaje, pero la estructura y el contenido serán consistentes durante todas las fases de desarrollo de SIGIC y en caso de requerir ajustes deben aplicarse para una uniformidad.


## Errores comunes

| Ejemplo | Motivo de rechazo |
|---------|-------------------|
| `// incrementa X` | Comentario redundante; no aporta información adicional al código. |
| `// Código de respaldo ↓↓↓↓` | El código comentado debe eliminarse del repositorio para evitar confusión. |
| Bug sin rastreo asociado | Todo comentario relacionado con errores debe incluir referencia a un ticket, TODO, FIXME o mecanismo de seguimiento. |



## Ejemplos

Tipos de comentarios permitidos

| Tipo | Descripción |
|------|-------------|
| Comentarios de bloque | Explican secciones o conceptos más amplios del código. |
| Comentarios de línea | Útiles para aclaraciones puntuales sobre una instrucción específica. |
| Comentarios de encabezado | Describen el propósito de un archivo, clase o función pública. |
| Comentarios TODO / FIXME | Marcadores útiles para mejoras o problemas conocidos. |

Ejemplos correctos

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


## Aplicación conforme al lenguaje

Las guías de estilo del lenguaje definirán el estilo de comentarios (uso de `//`, `#`, `/* */`, `""" """`, `/** */`), pero las reglas semánticas anteriores deben mantenerse sin excepción.

> Todos los comentarios de las  **[Guías oficiales de estilo](http://gitlab.geoint.mx/aaguirre99/gsuit-centrogeo/wikis/Gu%C3%ADas-oficiales-de-estilo)** forman parte del estándar de calidad del código de SIGIC y estarán sujetos a revisión. Comentarios incorrectos, desactualizados o innecesarios debe

</div>

# Estilo de codificación

<div align="justify">
Esta sección presenta una serie de convenciones sugeridas de formato del código fuente, orientadas a establecer una base común de legibilidad, coherencia y mantenibilidad en el desarrollo del proyecto SIGIC.

> Estas convenciones han sido definidas para ser aplicadas de forma transversal en los distintos lenguajes utilizados dentro del proyecto. Sin embargo, su implementación puede variar en función del lenguaje y del paradigma de programación.



## Propósito

Mantener un estilo uniforme en todos los archivos y módulos, de modo que el formato del código facilite su lectura, comprensión y mantenimiento a lo largo del desarrollo.


## Convenciones

1. **Indentación**

  * Usar espacios, no tabulaciones (tabs).
  * La cantidad de espacios puede variar según el lenguaje, pero debe mantenerse uniforme dentro de cada archivo.
  * Se debe seguir el estilo si es aplicable según la guía de estilos de Google.

2. **Longitud de línea**

  * Límite recomendado: 100 caracteres por línea.
  * Límite máximo: 120 caracteres.
  * Si se supera el límite, dividir la línea de forma lógica, sin afectar la legibilidad.

3. **Líneas en blanco**

   * Usar una línea en blanco para separar bloques lógicos.
   * Evitar líneas en blanco múltiples consecutivas.

4. **Llaves y delimitadores**

   * Usar delimitadores explícitos cuando el lenguaje lo permita o lo requiera, esto es, llaves, corchetes y paréntesis.
   * La ubicación de los delimitadores debe seguir el estilo definido en la guía oficial del lenguaje.
   * Evitar colocar múltiples instrucciones en una misma línea.

5. **Espaciado**

   * Incluir espacios:
     * Después de comas delimitadoras (por ejemplo, en argumentos de funciones).
     * Alrededor de operadores (`=`, `+`, `-`, etc.) en asignaciones simples.
   * No incluir espacio en definiciones de constantes o argumentos por nombre.
   * Incluir espacio después de palabras clave como `if`, `for`, `while`, `switch`, `catch`, antes del paréntesis.
   * Evitar espacios innecesarios dentro de llamadas a funciones, paréntesis o estructuras de control.

6. **Comentarios**

   * Alinear los comentarios con la indentación del bloque que documentan.
   * Colocar comentarios breves encima del bloque de código, no al final de la línea.
   * Comentarios extensos deben presentarse como bloques estructurados.
   * Cada función o clase debe tener comentarios en formato docstring.


## Estructura

Cuando sea compatible con el lenguaje, se recomienda el siguiente orden en los archivos fuente:

1. Encabezado de documentación (propósito del archivo)
2. Importaciones o dependencias
3. Declaración de constantes globales (si aplica)
4. Definición de clases, funciones o componentes
5. Código ejecutable (si aplica)
6. Exportaciones o exposición del módulo (si aplica)


## Errores comunes

| Ejemplo | Motivo de rechazo |
|---------|-------------------|
| `if (x) return;` | Omitir las llaves en estructuras condicionales afecta la legibilidad y aumenta errores. |
| Uso de tabs | Genera inconsistencias visuales. En Python, puede causar errores en tiempo de ejecución. |
| Líneas demasiado largas | Dificultan la lectura y complican ver los cambios en el historial. |
| Comentarios al final de línea | Afectan la legibilidad. |
| Espacio inconsistente | Rompe la uniformidad visual. |


## Ejemplos

### Ejemplo de formato correcto (pseudo-código)

```javascript
// Calcula el doble de un número dado

// Simulación de importación (como placeholder)
import * as math_utils from './math_utils.js'; // si existe un módulo externo

// Constantes globales
const FACTOR = 2;

// Función principal
function getProduct(number, factor = FACTOR) {
  return number * factor;
}

// Código ejecutable
const result = getProduct(4);
const other_result = getProduct(4, 6);

console.log(result);
console.log(other_result);

// Exportación del módulo
export { getProduct };
```


## Aplicación conforme al lenguaje

Las guías de estilo establecidas en la sección  **[Guías oficiales de estilo](http://gitlab.geoint.mx/aaguirre99/gsuit-centrogeo/wikis/Gu%C3%ADas-oficiales-de-estilo)** han sido adoptadas como referencia obligatoria dentro del Estándar Básico de Codificación del proyecto SIGIC. En todos los casos donde una convención sugerida en esta sección no sea aplicable, se deberá seguir la convención correspondiente de la guía oficial del lenguaje.

> :warning: **IMPORTANTE**\
> En caso de conflicto entre una convención sugerida y una convención oficial del lenguaje, prevalecerá lo definido por la guía de estilo.

</div>

# Estructura del código fuente

<div align="justify">
Esta sección presenta las convenciones sugeridas para la organización interna del código fuente en el proyecto SIGIC.

> Estas convenciones deben utilizarse siempre que sean compatibles con el contexto técnico, y alinearse con las guías de estilo oficiales del lenguaje correspondiente.

## Propósito

Establecer un modelo de estructura claro, predecible y escalable, sin imponer una única forma, permitiendo adaptaciones según el lenguaje de programación, el paradigma o la naturaleza del módulo.

## Convenciones

1. **Responsabilidad por archivo**

    Cada archivo dentro del proyecto debe cumplir una única función clara y estar estructurado de forma coherente. Esto permite mejorar la legibilidad, el mantenimiento y la escalabilidad del código.

   * Un archivo puede contener una clase, un componente, un conjunto de funciones relacionadas o una configuración específica, **pero no todo a la vez**.
   * Todos los archivos deben seguir una **estructura lógica ordenada**.
   * Debe mantenerse el **mismo orden y división** para todos los módulos similares del proyecto.
   * El orden debe ser **coherente entre archivos similares**, y reflejar la intención del módulo.

2. **Encabezados informativos**

    Cada archivo debe incluir un encabezado que indique:

    * Qué hace el archivo
    * Quién lo escribió
    * Fecha de creación/modificación (opcional si hay control de versiones)

> **Importante:** Cuando se utilice un framework con estructura predefinida, se deberá seguir la guía oficial del propio framework como referencia prioritaria para organizar el código.


## Estructura de un archivo

Se recomienda seguir el siguiente orden estructural dentro de cada archivo, ajustándose a la sintaxis y guías del lenguaje correspondiente:

1. Comentario de encabezado (propósito, autor, etc.)
2. Importaciones o dependencias externas
3. Constantes globales (si aplica)
4. Declaraciones de tipos, interfaces o estructuras (si aplica)
5. Funciones auxiliares (helpers)
6. Declaración de clase principal o función principal
7. Código de ejecución (si aplica)
8. Exportación / exposición de elementos (si aplica)

**Organización a nivel proyecto**

Además de la estructura dentro de cada archivo, se recomienda mantener una estructura de carpetas clara y modular en todo el repositorio.

```
sigic/
│
├── components/          → Interfaces, elementos visuales (si aplica)
├── services/            → Funciones de negocio o lógica de procesos
├── utils/               → Funciones auxiliares, validadores, parsers
├── models/              → Entidades, estructuras o tipos de datos
├── api/                 → Endpoints, integraciones externas
├── config/              → Configuración general, constantes, rutas
├── tests/               → Archivos de pruebas
└── docs/                → Documentación técnica
```
> **Importante:** En caso de que se implemente un framework que incluya una estructura recomendada de carpetas y archivos, se deberá **priorizar lo establecido en su guía oficial**.  
>  

> Dicha estructura podrá adoptarse total o parcialmente, siempre que **preserve los principios de claridad, modularidad y responsabilidad única** definidos en el presente estándar.

Cada carpeta debe seguir el mismo principio: una sola responsabilidad y archivos bien estructurados dentro.

## Errores comunes

| Situación | Por qué se debe evitar |
|-----------|------------------------|
| Archivos con múltiples clases sin relación | Genera confusión sobre la función del archivo |
| Código de lógica mezclado con presentación | Dificulta el mantenimiento y la realización de pruebas |
| Código no modular o repetido | Aumenta la probabilidad de errores y complica el desarrollo |
| Código de prueba dentro de módulos productivos | Puede afectar la calidad y seguridad al desplegar el sistema |

## Ejemplos

**Ejemplo de estructura comentada (pseudo-código)**

```javascript
// saludoUsuario.js
// Imprime un saludo personalizado en consola.
// Autor: Equipo de desarrollo
// Fecha: 2025-05-02

// 2. Importaciones
import readline from 'readline';

// 3. Constantes globales
const GREETING_BASE = 'Hello';

// 4. Tipos / estructuras (No aplica)

// 5. Función auxiliar
function generateGreeting(name) {
  return `${GREETING_BASE}, ${name}!`;
}

// 6. Función principal
function greetUser(name) {
  console.log(generateGreeting(name));
}

// 7. Código de ejecución
const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

rl.question('¿Cuál es tu nombre? ', (name) => {
  greetUser(name);
  rl.close();
});

// 8. Exportación (si aplica)
export { greetUser };
```

## Aplicación conforme al lenguaje

Estas convenciones se ofrecen como modelo estructural base y pueden ajustarse conforme a:

* El lenguaje de programación que se implemente
* El estilo arquitectónico del módulo (por ejemplo, funcional y orientado a objetos)
* La guía base  de estilo del lenguaje que se proporciona en la sección  **[Guías oficiales de estilo](http://gitlab.geoint.mx/aaguirre99/gsuit-centrogeo/wikis/Gu%C3%ADas-oficiales-de-estilo)**.

> En todos los casos, debe mantenerse el orden lógico, la claridad estructural y el principio de responsabilidad única.
> **Nota:** En caso de que se adopte un framework que defina una estructura propia de archivos y componentes, se deberá **dar prioridad a su guía oficial**, siempre que dicha estructura **mantenga la coherencia con los principios generales** establecidos en este estándar.

</div>

