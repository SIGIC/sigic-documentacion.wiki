# 1. Introducción
Este documento define al Estándar Nacional de Metadatos como un conjunto de lineamientos que establecen un marco común y aplicable a diversos proyectos, dominios y tipos de datos. Por ello, se propone un sistema de clasificación que agrupa los recursos según sus similitudes, con los siguientes perfiles temáticos:  
- Instituciones  
- Producción académica  
- Recursos numéricos y tabulares  
- Recursos geoespaciales  
- Servicios digitales  

El documento mantiene neutralidad tecnológica y admite múltiples serializaciones, para su aplicación en distintos entornos institucionales. Su adopción busca reducir la fragmentación semántica, mejorar el descubrimiento y reuso de la información, fortalecer la rendición de cuentas y la reproducibilidad, y permitir el intercambio de metadatos a nivel nacional e internacional.  
Fue desarrollado de manera colaborativa por el Centro de Investigación en Ciencias de Información Geoespacial (CentroGeo), a través del Sistema Integral de Gestión de Información Científica (SIGIC), y la Secretaría de Ciencia, Humanidades, Tecnología e Innovación (SECIHTI), como parte de una estrategia para fortalecer la gobernanza de la información y apoyar una política de ciencia abierta en México.

# 2. Objetivo
Establecer las disposiciones técnicas mínimas para la generación, estructuración, documentación, validación e interoperabilidad de metadatos, aplicables a los recursos de información científica, tecnológica, humanística, documental, educativa y geoespacial en México.

## Objetivos específicos
Asegurar que los sistemas, plataformas, repositorios y mecanismos de gestión de información:  
- Utilicen estructuras de metadatos coherentes con normas internacionales;  
- Documenten de forma completa, trazable y reutilizable los recursos generados con fondos públicos;  
- Garanticen la interoperabilidad nacional e internacional mediante formatos abiertos y vocabularios normalizados;  
- Cumplan con lo establecido en la legislación mexicana relativa al acceso abierto, transparencia, protección de datos personales.

# 3. Alcance
Estos lineamientos se aplican a todas las instituciones públicas o privadas que generen, gestionen, publiquen metadatos y recursos de información vinculados con actividades de investigación científica, tecnológica, humanística, educativa, documental y de innovación en México. Asimismo, son aplicables a personas físicas que hayan realizado investigación en el extranjero con recursos públicos y deban documentar, depositar o difundir sus resultados mediante metadatos en repositorios, catálogos o plataformas de acceso público nacional.

## Alcance normativo y técnico
Este estándar no impone restricciones sobre:  
- El modelo tecnológico empleado por las instituciones;  
- El dominio disciplinario o sectorial del recurso;  
- La infraestructura de publicación o resguardo utilizada.  

Sin embargo, su aplicación será obligatoria para asegurar:  
- Compatibilidad semántica y técnica entre sistemas heterogéneos;  
- Reutilización y cosecha de metadatos;  
- Cumplimiento normativo con la legislación mexicana vigente en materia de transparencia, ciencia abierta, protección de datos personales y propiedad intelectual.


# 4. Definiciones

Para los efectos de este estándar, se entenderá por los siguientes términos:

| Término | Definición |
|--------|------------|
| Metadatos | Datos estructurados que describen, explican, localizan o facilitan la recuperación, uso o gestión de otros datos o recursos de información. Proporcionan información sobre el contenido, calidad, condición, estructura, contexto y otros atributos de los datos. |
| Recurso de información | Cualquier entidad digital, física o conceptual susceptible de ser descrita mediante metadatos, como documentos, conjuntos de datos, servicios, publicaciones, eventos, objetos digitales o infraestructura. |
| Bloque de metadatos | Conjunto organizado de elementos de metadatos que describen un aspecto común del recurso, como su identificación, autoría, cobertura, licencias o relaciones. |
| Elemento de metadato | Unidad mínima de información que describe una característica específica del recurso. Puede ser obligatorio, condicional u opcional según su función y contexto. |
| Interoperabilidad | Capacidad de diferentes sistemas, plataformas o aplicaciones para intercambiar información y utilizarla de forma efectiva, sin necesidad de intervención adicional del usuario. |
| Identificador persistente | Código único, permanente e inequívoco que permite referenciar de manera estable un recurso. |
| Vocabulario controlado | Conjunto cerrado y autorizado de términos empleados para describir recursos de forma normalizada y coherente, evitando ambigüedades y facilitando la interoperabilidad semántica. |
| Ontología | Modelo formal que define un conjunto de conceptos y relaciones dentro de un dominio específico, utilizado para representar conocimiento y facilitar el procesamiento automatizado de la información. |
| Cobertura espacial | Área geográfica a la que se refiere el recurso. Puede expresarse mediante coordenadas, límites administrativos, polígonos u otros sistemas de referencia espacial. |
| Cobertura temporal | Intervalo de tiempo en el que se desarrolla, aplica o es válido el recurso. |
| GeoJSON | Formato de datos basado en JSON diseñado para representar estructuras espaciales simples y sus atributos. |
| GPKG (GeoPackage) | Formato abierto y estándar para bases de datos geoespaciales, definido por el Open Geospatial Consortium (OGC). |
| WMS / WFS / CSW | Estándares OGC para la publicación y consulta de mapas (WMS), objetos geográficos (WFS) y catálogos de metadatos (CSW) a través de servicios web. |
| ORCID | Identificador persistente para investigadores y autores, reconocido internacionalmente. |
| UUID (Universally Unique Identifier) | Identificador único de 128 bits generado para distinguir objetos o registros sin ambigüedad en un entorno distribuido. |
| SIGIC | Sistema Integral de Gestión de Información Científica. Iniciativa orientada a articular la infraestructura de información científica y tecnológica de México mediante esquemas interoperables. |
| CentroGeo | Centro de Investigación en Ciencias de Información Geoespacial, responsable del desarrollo del SIGIC y promotor del presente estándar. |
| SECIHTI | Secretaría de Ciencia, Humanidades, Tecnología e Innovación. Autoridad responsable de la coordinación nacional de las políticas de ciencia abierta y gobernanza de datos. |
| ISO 19115 | Norma internacional que define la estructura de metadatos para la descripción de información geográfica y servicios relacionados. Aplicable a todos los recursos con componente geoespacial. |
| ISO 19139 | Esquema XML para la codificación y validación de metadatos definidos por ISO 19115. Recomendado para interoperabilidad automatizada en entornos geoespaciales. |
| Dublin Core Metadata Element Set (DCMES) | Conjunto de 15 elementos básicos para describir recursos digitales. Base para describir documentos, publicaciones, archivos y objetos digitales. |
| DataCite Metadata Schema | Esquema para la identificación y citación de conjuntos de datos. Utilizado para asignación de DOI, atribución y citabilidad de recursos científicos. |
| CERIF (Common European Research Information Format) | Modelo de datos para describir información científica, incluyendo proyectos, personal, organizaciones, publicaciones y resultados. Referente para estructuras institucionales de investigación. |
| Schema.org | Vocabulario estructurado para describir información en la web de forma semántica. Facilita la interoperabilidad con buscadores y portales. |


# 5. Fundamento técnico

Este documento adopta como base un conjunto de estándares técnicos internacionales reconocidos en materia de metadatos, con el fin de garantizar la interoperabilidad, la sostenibilidad de los registros y su compatibilidad con infraestructuras de información globales. Estos estándares han sido seleccionados en función de su estabilidad, aplicación multisectorial, soporte comunitario y relevancia normativa.  
No obstante, si algún tipo de dato, requisito técnico o ámbito temático no estuviera contemplado explícitamente, se incorporará de forma progresiva mediante anexos, perfiles temáticos o guías de referencia oficiales, sin modificar el Núcleo Mínimo ni comprometer la interoperabilidad y la retrocompatibilidad.

# 6. Estándares adoptados

Los estándares que se detallan a continuación conforman la base normativa para la implementación de este modelo de metadatos. La selección de formatos y estructuras debe alinearse con el estándar aplicable a cada tipo de recurso. Esta lista podrá actualizarse conforme a la evolución normativa y tecnológica. Los elementos definidos en este modelo derivan de estos marcos internacionales e incorporan mapeos explícitos a sus vocabularios, elementos y estructuras, sin modificarlos ni reinterpretarlos.

| Recurso                             | Estándar(es) Internacional(es)             |
|------------------------------------|--------------------------------------------|
| Producción científica (artículos, tesis, documentación) | Dublin Core / DataCite, ORCID               |
| Conjuntos de datos (datasets)      | DataCite / JSON-LD                         |
| Recursos geoespaciales             | ISO 19115 / ISO 19139, OGC                 |
| Proyectos de investigación         | CERIF / DataCite                           |
| Eventos y actividades científicas  | Dublin Core / Schema.org                   |
| Infraestructura científica         | CERIF / Schema.org                         |
| Perfiles de investigadores         | ORCID / CERIF                              |
| Material de divulgación            | Dublin Core / Schema.org                   |
| Recursos multilingües              | Dublin Core + ISO639-3                     |

# 7. Ciclo de Vida de los Metadatos

Este documento reconoce que los metadatos no son elementos estáticos, sino componentes vivos de los sistemas de información. Su calidad y funcionalidad dependen del cumplimiento de un ciclo de vida técnico y administrativo que garantiza su vigencia, trazabilidad y reutilización.

## 7.1 Etapas del ciclo de vida

El ciclo de vida de los metadatos contempla las siguientes etapas normativas:

- **Generación:** Deberá cumplir con la estructura mínima obligatoria definida (ver Anexo A.1) y utilizar identificadores persistentes cuando aplique.  
- **Validación:** Deberá verificar que los elementos de metadatos cumplen con las reglas de codificación, dominios de valor, estructuras de formato y correspondencia con los estándares internacionales mencionados (ver Sección 6).  
- **Publicación:** Deberá preservar la integridad del registro y permitir su consulta por terceros.  
- **Actualización:** Toda actualización debe estar registrada con una marca de tiempo y el responsable de la modificación.  
- **Versionamiento:** Debe permitir recuperar el historial completo de cambios e identificar versiones activas o archivadas.  
- **Preservación:** Debe garantizar la disponibilidad a largo plazo del registro, incluso si el recurso asociado deja de estar activo.  
- **Desactivación o depósito final:** Cuando un recurso sea retirado, sustituido o deje de estar disponible, su registro de metadatos debe ser marcado como inactivo, pero conservado en el sistema.  

Cada etapa del ciclo de vida deberá contar con responsables identificables, ya sea individuos, sistemas o instituciones. Las instituciones deberán documentar internamente sus flujos de gestión de metadatos.


# 8. Modelo General del Metadato

Para la descripción estructurada y estandarizada de recursos de información, se propone una estructura base, la cual debe estar organizada en bloques funcionales. Cada bloque debe agrupar elementos de metadatos que cumplan una función específica en el ciclo de vida del recurso.

## 8.1 Bloques funcionales

| Bloque                        | Función                                                                 |
|------------------------------|-------------------------------------------------------------------------|
| Identificación               | Describir de forma general el recurso (título, resumen, tipo, palabras clave, identificadores). |
| Autoría y responsabilidad    | Registrar a los autores, colaboradores, instituciones y sus roles.      |
| Cobertura                    | Detallar los ámbitos espacial, temporal y temático del recurso.         |
| Acceso y licencias           | Definir condiciones de acceso, uso, licenciamiento y restricciones legales. |
| Producción y resultados      | Documentar productos o resultados asociados al recurso.                 |
| Proyectos y financiamiento   | Relacionar el recurso con proyectos, programas, fuentes de financiamiento y convenios. |
| Infraestructura y servicios  | Describir equipos, instalaciones, servicios técnicos o científicos relacionados. |
| Eventos y divulgación        | Registrar participación en congresos, talleres, seminarios u otras actividades académicas. |
| Relaciones                   | Identificar recursos vinculados (versiones, dependencias, citaciones, componentes). |
| Administración de metadatos | Contiene información técnica del propio registro (fechas, responsable, actualizaciones, versionado). |

Cada bloque deberá estar compuesto por elementos de metadatos definidos conforme a los estándares internacionales (ver Sección 6) y clasificados por nivel de obligatoriedad.  
Algunos campos dentro de estos bloques deberán emplear vocabularios controlados definidos (ver Anexo A3), con el fin de garantizar consistencia terminológica, trazabilidad y compatibilidad semántica.

## 8.2 Reglas de obligatoriedad

Los elementos de metadatos definidos en este estándar se clasifican en tres niveles de obligatoriedad:

- **Obligatorios (O):** Campos que deben documentarse en todos los registros sin excepción. No se permite que estos campos estén vacíos. El uso de valores sustitutos como "no especificado" o "desconocido" no es parte de esta especificación y queda bajo la responsabilidad de cada implementación, siempre y cuando no se registren como nulos o vacíos.
- **Condicionales (C):** Campos requeridos solo cuando se cumplen ciertas condiciones contextuales. Cuando la condición se cumple, el campo se considera obligatorio y aplica la misma regla: no debe estar vacío.
- **Opcionales (Opc):** Campos cuya inclusión es recomendada, pero no obligatoria. Su ausencia no invalida el registro, aunque su documentación agrega valor.

Esta especificación define la obligatoriedad a nivel de campo, no de contenido. El tratamiento de datos desconocidos o incompletos debe ser definido por cada institución implementadora, pero nunca debe resultar en un campo obligatorio vacío.

## 8.3 Descripción técnica de los elementos

Todo elemento del modelo general deberá estar documentado conforme a los siguientes elementos mínimos, no obstante, el orden de los atributos aquí enlistados no es obligatorio:

| Campo                         | Descripción |
|------------------------------|-------------|
| Número secuencial            | Identificador único del campo. |
| Nombre del campo             | Nombre técnico del elemento según nomenclatura del estándar. |
| Prefijo o subprefijo         | Identificador corto de un espacio de nombres que agrupa elementos del modelo del núcleo mínimo y/o de perfiles temáticos. |
| Nombre en el estándar internacional | Equivalente reconocido. |
| Referencia URI               | URI asociada al metadato que permite su comprensión e interoperabilidad en distintos sistemas. |
| Descripción funcional        | Explicación breve y precisa del propósito del campo. |
| Tipo de dato                 | Tipo de valor permitido: texto, número, fecha, lista, booleano, identificador. |
| Dominio de valores           | Vocabulario controlado, lista abierta o formato de codificación requerido. |
| Nivel de obligatoriedad      | Obligatorio (O), Condicional (C), Opcional (Opc). |
| Repetibilidad                | Indica si el campo puede aparecer más de una vez (Sí / No). |
| Ejemplo(s)                   | Representación concreta y válida del valor esperado. |
| Idioma                       | Lengua del contenido textual, conforme a ISO 639-1/3. |
| Fecha de creación            | Fecha en que el campo fue incluido en el esquema. |
| Fecha de última actualización| Última modificación registrada del campo. |

Estos campos pueden ser complementados por otros adicionales cuando se requiera, como: formato sintáctico, unidad de medida, versión, estado de vigencia u observaciones técnicas.

## 8.4 Criterios adicionales

**a) Campos de fecha**  
Deben seguir el formato ISO 8601: YYYY-MM-DD.  

**b) Campos de idioma**  
Se codifican en minúsculas, usando ISO 639-1 (es, en) o ISO 639-3 (nah) si es necesario mayor granularidad.  

**c) Identificadores**  
Deben usar, cuando esté disponible:  
- DOI: para conjuntos de datos o publicaciones  
- ORCID: para autores  
- UUID: para registros internos o técnicos  
- URI: para recursos web persistentes  
- RORID: para instituciones  

## 8.5 Flexibilidad y extensibilidad

Toda propuesta de incorporación de nuevos elementos deberá observar los siguientes principios:

- **Compatibilidad semántica:** El nuevo campo debe integrarse sin generar ambigüedad con elementos existentes.  
- **Justificación técnica o normativa:** Deberá derivarse de una necesidad operativa, legal, científica o tecnológica verificable.  
- **No duplicidad:** No deberá replicar funcionalidades ya cubiertas por campos existentes.  

## 8.6 Perfiles temáticos

Los perfiles temáticos se definen como estructuras que permiten consolidar la información y facilitar la incorporación o desagregación de datos según el tipo de recurso.  
Los perfiles actualmente definidos incluyen:

- Entidades productoras.  
- Producción académica, documental y multimedia.  
- Datos numéricos y tabulares.  
- Datos geoespaciales.  
- Servicios y recursos digitales.  

Los campos específicos de cada perfil se detallan en el Anexo A2.

### 8.6.1 Incorporación de nuevas extensiones temáticas

Cuando la institución responsable o sistema identifique la necesidad de incluir un nuevo conjunto de elementos, este podrá integrarse como un nuevo perfil temático, siempre que se cumplan los principios de flexibilidad y extensibilidad establecidos (ver Sección 8.5), y que se respeten los siguientes lineamientos obligatorios:

- No modificar el núcleo mínimo común, que define los elementos esenciales aplicables a todos los recursos (ver Anexo A1).  
- Permitir la interoperabilidad mediante correspondencias explícitas con otros modelos o esquemas de metadatos (ver Anexo A2).  

## 8.7 Representación técnica

El modelo general debe ser representado al menos en:

- JSON Schema para validación técnica.  
- XML Schema para interoperabilidad estructurada.  
- RDF (Turtle/JSON-LD) para publicación semántica y en la web.  

## 8.8 Mecanismos de publicación

Los registros de metadatos deberán ser expuestos públicamente mediante:

- Plataformas institucionales o nacionales interoperables;  
- Repositorios de acceso abierto;  
- Catálogos de datos abiertos o científicos;  
- Servicios web geoespaciales, en caso de datos con componente espacial.  

Cada registro deberá:

- Incluir al menos el núcleo mínimo obligatorio (ver Anexo A1);  
- Estar identificado mediante un identificador persistente (ver Sección 8.4.c);  
- Incorporar una marca de tiempo de última actualización.  

## 8.9 Niveles de exposición

| Nivel         | Descripción                                                        |
|---------------|--------------------------------------------------------------------|
| Interno       | Registros accesibles sólo dentro del sistema institucional.       |
| Institucional | Registros compartidos dentro del ecosistema de una red, alianza o consorcio. |
| Nacional      | Registros publicados en plataformas o portales nacionales integradores. |
| Internacional | Registros cosechables por infraestructuras globales.              |

## 8.10 Validación y versionado

El modelo deberá implementar mecanismos que permitan:

- Validación automática del cumplimiento estructural y semántico del estándar;  
- Versionamiento explícito de registros mediante historial de cambios, con fechas y responsables;  
- Indicación del estado de publicación del registro (activo, borrador, desactivado).  

# 9. Semántica y Nombres

La definición, uso e interpretación de cada elemento de metadatos debe estar respaldada por una semántica explícita y documentada, con el objetivo de garantizar:

- Coherencia en la descripción entre sistemas heterogéneos;
- Precisión en los procesos de cosecha, integración o transformación de registros;
- Comprensibilidad por parte de humanos y máquinas en entornos interoperables.

## 9.1 Reglas de nomenclatura

Los nombres de los elementos de metadatos en el modelo nacional deben cumplir con las siguientes reglas:

| Criterio             | Reglas                                                                 |
|----------------------|------------------------------------------------------------------------|
| Unicidad             | Cada elemento debe tener un nombre único dentro del esquema.           |
| Lenguaje natural técnico | Utilizar español técnico claro, evitando ambigüedades o interpretaciones múltiples. |
| Estilo               | Emplear nombres en minúscula con guiones bajos (snake_case) para dar consistencia técnica. |
| Longitud             | Evitar abreviaciones innecesarias; privilegiar nombres comprensibles.  |
| Jerarquía semántica  | Reflejar relaciones de dependencia o agrupación si aplica.             |

En anexos y esquemas técnicos, los nombres de campo se consignarán exclusivamente en *snake_case* sin acentos. Las etiquetas visibles al usuario pueden mantener acentos.

## 9.2 Correspondencia internacional

Cada elemento definido debe especificar su correspondencia semántica con uno o más elementos reconocidos en los estándares internacionales adoptados (ver Sección 6). Estas correspondencias deberán documentarse explícitamente para cada campo, incluyendo:

- Nombre en el estándar de origen.
- URI o esquema de referencia si aplica.
- Equivalencia semántica (exacta, parcial o aproximada).

En el caso de los vocabularios controlados, los términos también deberán aplicarse conforme a lo detallado en el Anexo A3.

## 9.3 Prefijo nacional `mxm:` y estructura extensible por perfiles

Con el fin de facilitar la trazabilidad, interoperabilidad y organización semántica del modelo nacional de metadatos, se definirá el espacio de nombres `mxm` (mx metadato): como identificador técnico del vocabulario base definido en este documento.  
El prefijo `mxm:` será utilizado para todos los elementos definidos en el espacio de nombres principal, cuando se requiera su representación técnica en los esquemas definidos (ver Sección 8.7).

### 9.3.1 Espacio de nombres

El espacio de nombres (*namespace*) asociado al modelo nacional es:
 mxm: https://datos.gob.mx/ns/mxm#


### 9.3.2 Extensión temática mediante suprefijos

Con el objetivo de permitir la especialización del modelo sin alterar su estructura base, se autoriza el uso de suprefijos para representar perfiles temáticos o dominios específicos. Cada suprefijo deberá seguir la convención:

- mxm[xxx]: https://datos.gob.mx/ns/mxm/xxx#

Donde `xxx` es una sigla temática estandarizada.


- mxm[geo]: https://datos.gob.mx/ns/mxm/xxx#
- mxm[pub]: https://datos.gob.mx/ns/mxm/xxx#
- mxm[tab]: https://datos.gob.mx/ns/mxm/xxx#
- mxm[srv]: https://datos.gob.mx/ns/mxm/xxx#
- mxm[prd]: https://datos.gob.mx/ns/mxm/xxx#


Se definen los siguientes suprefijos correspondientes a los perfiles temáticos definidos en la sección 8.6:

| Subprefijo  | Dominio / Perfil Temático                                                                 |
|-------------|--------------------------------------------------------------------------------------------|
| `mxmgeo:`   | Metadatos geoespaciales                                                                   |
| `mxmpub:`   | Publicaciones de materiales generados en procesos de investigación, docencia o difusión científica |
| `mxmtab:`   | Datos tabulares y estadísticos                                                             |
| `mxmsrv:`   | Servicios digitales o web                                                                  |
| `mxmprd:`   | Entidades productoras                                                                      |

### 9.3.3 Reglas de aplicación

- El prefijo `mxm:` debe usarse en implementaciones técnicas para declarar los elementos definidos en el núcleo mínimo (ver Anexo A1).
- Los subprefijos temáticos deben usarse sólo cuando el elemento forme parte de un perfil especializado oficialmente adoptado (ver Anexo A2).
- Todo elemento debe incluir un mapeo semántico a su equivalente internacional (ver Sección 9.2), sin duplicar ni reinterpretar su significado.
- En los contextos técnicos, los prefijos deberán declararse explícitamente (e.g., en cabeceras RDF, contextos JSON-LD o `xmlns:` en XML).

### 9.3.4 Lineamientos para nuevas extensiones

Las instituciones que requieran definir elementos adicionales deberán:

- Utilizar subprefijos derivados de `mxm:` que sigan la convención aquí establecida;
- Justificar técnicamente la incorporación del nuevo perfil o bloque;
- Documentar completamente los nuevos elementos, conforme a los criterios definidos en la Sección 8.3;
- Respetar la estructura general del modelo y evitar duplicidades.

Cada nuevo perfil temático deberá registrarse en el Anexo A2, y sus elementos documentarse, con su mapeo correspondiente.
