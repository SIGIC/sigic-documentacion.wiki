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
| Producción científica (artículos, tesis, documentación) | [Dublin Core](https://www.dublincore.org/) / [DataCite](https://datacite.org/), [ORCID](https://orcid.org/)               |
| Conjuntos de datos (datasets)      | [DataCite](https://datacite.org/)/ [JSON-LD](https://json-ld.org/)                        |
| Recursos geoespaciales             | [ISO 19115](https://www.iso.org/standard/53798.html) / [ISO 19139](https://www.iso.org/standard/67253.html), OGC                 |
| Proyectos de investigación         | [CERIF](https://eurocris.org/services/main-features-cerif) /[DataCite](https://datacite.org/)                          |
| Eventos y actividades científicas  | [Dublin Core](https://www.dublincore.org/)/ [Schema.org](https://schema.org/)                   |
| Infraestructura científica         | [CERIF](https://eurocris.org/services/main-features-cerif) / [Schema.org](https://schema.org/)                        |
| Perfiles de investigadores         | [ORCID](https://orcid.org/) /[CERIF](https://eurocris.org/services/main-features-cerif)                              |
| Material de divulgación            | [Dublin Core](https://www.dublincore.org/) / [Schema.org](https://schema.org/)                  |
| Recursos multilingües              | [Dublin Core](https://www.dublincore.org/) + [ISO639-3](https://iso639-3.sil.org/code_tables/639/data)                     |

# 7. Ciclo de Vida de los Metadatos

Este documento reconoce que los metadatos no son elementos estáticos, sino componentes vivos de los sistemas de información. Su calidad y funcionalidad dependen del cumplimiento de un ciclo de vida técnico y administrativo que garantiza su vigencia, trazabilidad y reutilización.

## 7.1 Etapas del ciclo de vida

El ciclo de vida de los metadatos contempla las siguientes etapas normativas:

- **Generación:** Deberá cumplir con la estructura mínima obligatoria definida [ver Anexo A1. Núcleo Mínimo](#anexo-a1-.-nucleo-minimo)
 y utilizar identificadores persistentes cuando aplique.  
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




# Anexo A1. Núcleo Mínimo

El presente anexo establece el conjunto mínimo de campos de metadatos que todo sistema, repositorio o plataforma debe implementar para asegurar la interoperabilidad, trazabilidad, descubrimiento y reutilización de los recursos de información, conforme a los principios de gestión de datos establecidos en este documento y en alineación con las buenas prácticas internacionales en materia de metadatos.

La tabla incluida a continuación se construye con base en las columnas definidas en la Sección 8.3. El atributo **Idioma** es aplicable a todos los campos y deberá especificarse estrictamente en español.

Se excluyen de esta tabla, con fines de ejemplificación, los campos **Fecha de creación** y **Fecha de última actualización**, en virtud de que dichos elementos forman parte de la lógica propia de implementación.

1.1 Identificador (O)

- **Campo:** `mxm:identificador`  
- **Nombre en el estándar internacional:** `datacite:identifier`  
- **Referencia URI:** https://schema.datacite.org/meta/kernel-4.5/metadata.xsd  
- **Descripción:** Identificador único del recurso  
- **Tipo de dato:** Texto / URI  
- **Dominio de valores:** DOI, Handle, ARK, URL, ISBN, ISSN  
- **Repetibilidad:** No  
- **Ejemplo:** https://doi.org/10.1234/abc

1.2 Título del recurso/elemento (O)

- **Campo:** `mxm:titulo`  
- **Nombre en el estándar internacional:** `dc:title`  
- **Referencia URI:** http://purl.org/dc/elements/1.1/title  
- **Descripción:** Nombre oficial o asignado al recurso  
- **Tipo de dato:** Texto  
- **Dominio de valores:** Libre  
- **Repetibilidad:** No  
- **Ejemplo:** Atlas de Cuencas de México

1.3 Autor (O)

- **Campo:** `mxm:autor`  
- **Nombre en el estándar internacional:** `dc:creator`  
- **Referencia URI:** http://purl.org/dc/elements/1.1/creator  
- **Descripción:** Nombre del autor del recurso  
- **Tipo de dato:** Texto  
- **Dominio de valores:** Libre  
- **Repetibilidad:** No  
- **Ejemplo:** García, Juan

1.4 Resumen del elemento (Opc)

- **Campo:** `mxm:resumen`  
- **Nombre en el estándar internacional:** `dct:abstract`  
- **Referencia URI:** http://purl.org/dc/terms/abstract  
- **Descripción:** Descripción general o sumario del recurso  
- **Tipo de dato:** Texto  
- **Dominio de valores:** Libre  
- **Repetibilidad:** No  
- **Ejemplo:** Estudio sobre la distribución de cuencas en México

1.5 Fecha de publicación (O)

- **Campo:** `mxm:fecha_publicacion`  
- **Nombre en el estándar internacional:** `dct:issued`  
- **Referencia URI:** http://purl.org/dc/terms/issued  
- **Descripción:** Fecha de publicación del recurso  
- **Tipo de dato:** Fecha  
- **Dominio de valores:** ISO 8601 - YYYY-MM-DD  
- **Repetibilidad:** No  
- **Ejemplo:** 2025-01-15

1.6 Fecha de creación (O)

- **Campo:** `mxm:fecha_creacion`  
- **Nombre en el estándar internacional:** `dct:created`  
- **Referencia URI:** http://purl.org/dc/terms/created  
- **Descripción:** Fecha en que el recurso fue creado o compilado  
- **Tipo de dato:** Fecha  
- **Dominio de valores:** ISO 8601 - YYYY-MM-DD  
- **Repetibilidad:** No  
- **Ejemplo:** 2024-11-10

1.7 Fecha de actualización (C)

- **Campo:** `mxm:fecha_actualizacion`  
- **Nombre en el estándar internacional:** `dct:modified`  
- **Referencia URI:** http://purl.org/dc/terms/modified  
- **Descripción:** Fecha de última modificación o revisión del recurso  
- **Tipo de dato:** Fecha  
- **Dominio de valores:** ISO 8601 - YYYY-MM-DD  
- **Repetibilidad:** No  
- **Ejemplo:** 2025-09-20



1.8 Licencia del elemento (O)

- **Campo:** `mxm:licencia`  
- **Nombre en el estándar internacional:** `dc:rights`  
- **Referencia URI:** http://purl.org/dc/elements/1.1/rights  
- **Descripción:** Tipo de licencia o condiciones de uso del recurso  
- **Tipo de dato:** Texto / URI  
- **Dominio de valores:** SPDX / CC  
- **Repetibilidad:** No  
- **Ejemplo:** https://creativecommons.org/licenses/by/4.0/



1.9 Idioma del elemento (O)

- **Campo:** `mxm:idioma`  
- **Nombre en el estándar internacional:** `dc:language`  
- **Referencia URI:** http://purl.org/dc/elements/1.1/language  
- **Descripción:** Idioma principal del recurso  
- **Tipo de dato:** Código  
- **Dominio de valores:** Código de idioma ISO 639-1 (2 letras)  
- **Repetibilidad:** No  
- **Ejemplo:** es



1.10 Palabras clave (O)

- **Campo:** `mxm:palabras_clave`  
- **Nombre en el estándar internacional:** `dc:subject`  
- **Referencia URI:** http://purl.org/dc/elements/1.1/subject  
- **Descripción:** Términos o frases que describen el contenido del recurso  
- **Tipo de dato:** Texto  
- **Dominio de valores:** Libre  
- **Repetibilidad:** Sí  
- **Ejemplo:** geografía; hidrología; México


1.11 Institución afiliada del elemento (O)

- **Campo:** `mxm:institucion`  
- **Nombre en el estándar internacional:** `dc:publisher`  
- **Referencia URI:** http://purl.org/dc/elements/1.1/publisher  
- **Descripción:** Entidad responsable de publicar o mantener el recurso  
- **Tipo de dato:** Referencia a Institución (ID/URI) + etiqueta  
- **Dominio de valores:** ROR, ISNI, URL institucional oficial o ID interno  
- **Repetibilidad:** Sí  
- **Ejemplo:** `{"id": "https://ror.org/XXXXXXXXX", "label": "CentroGeo"}`


1.12 Perfil temático al que corresponde el elemento (O)

- **Campo:** `mxm:perfil_recurso`  
- **Nombre en el estándar internacional:** `dct:type`  
- **Referencia URI:** http://purl.org/dc/terms/type  
- **Descripción:** Perfil temático correspondiente  
- **Tipo de dato:** Texto  
- **Dominio de valores:** Catálogo controlado  
- **Repetibilidad:** No  
- **Ejemplo:** datos_geoespaciales

1.13 Número de versión del recurso (Opc)

- **Campo:** `mxm:version`  
- **Nombre en el estándar internacional:** `dct:hasVersion`  
- **Referencia URI:** http://purl.org/dc/terms/hasVersion  
- **Descripción:** Número o designación de la versión del recurso  
- **Tipo de dato:** Texto  
- **Dominio de valores:** Libre  
- **Repetibilidad:** No  
- **Ejemplo:** v1.2



1.14 Cobertura temporal del recurso (Opc)

- **Campo:** `mxm:cobertura_tamporal`  
- **Nombre en el estándar internacional:** `dct:temporal`  
- **Referencia URI:** http://purl.org/dc/terms/temporal  
- **Descripción:** Periodo temporal cubierto por el recurso (fecha, año o rango)  
- **Tipo de dato:** Fecha / Intervalo  
- **Dominio de valores:** ISO 8601 - YYYY-MM-DD/YYYY-MM-DD  
- **Repetibilidad:** No  
- **Ejemplo:** 2025-01-01/2025-12-31


1.15 Cobertura espacial/territorial del recurso (C)

- **Campo:** `mxm:cobertura_espacial`  
- **Nombre en el estándar internacional:** `dct:spatial`  
- **Referencia URI:** http://purl.org/dc/terms/spatial  
- **Descripción:** Área geográfica cubierta por el recurso (país, región, bbox)  
- **Tipo de dato:** Texto / Código / Coordenadas  
- **Dominio de valores:** BBOX  
- **Repetibilidad:** No  
- **Ejemplo:** MX; 19.2,-99.3,19.5,-98.9


1.16 Página web del recurso (O)

- **Campo:** `mxm:url_recurso`  
- **Nombre en el estándar internacional:** `schema:url`  
- **Referencia URI:** https://schema.org/url  
- **Descripción:** Página web donde el recurso puede ser consultado  
- **Tipo de dato:** URI  
- **Dominio de valores:** URL  
- **Repetibilidad:** No  
- **Ejemplo:** https://datos.centrogeo.org/item/123

---

1.17 Correo de contacto (O)

- **Campo:** `mxm:correo_contacto`  
- **Nombre en el estándar internacional:** `schema:email`  
- **Referencia URI:** https://schema.org/email  
- **Descripción:** Dirección de correo electrónico del responsable o contacto técnico  
- **Tipo de dato:** Texto / URI  
- **Dominio de valores:** Email válido  
- **Repetibilidad:** No  
- **Ejemplo:** contacto@centrogeo.mx


# Anexo A2. Perfiles Temáticos de Metadatos

Los perfiles temáticos extendidos deben aplicarse a los recursos correspondientes, complementando al Núcleo Mínimo. Es importante destacar que estos perfiles no son limitativos. Un mismo recurso puede cumplir con las características de varios perfiles temáticos, los campos de los perfiles temáticos que apliquen deberán integrarse de manera conjunta y declararse con el subprefijo nacional correspondiente (Sección 9.3.2), antepuesto al nombre del campo.


## A2.1 Recursos Geoespaciales

Información que representa fenómenos geográficos o territoriales mediante geometrías, imágenes o cartografía digital. Comprende:

- Vectoriales: SHP, GeoPackage, GeoJSON, entre otros
- Raster: imágenes satelitales, ortofotos, entre otros
- Cartografía procesada: mapas temáticos, capas digitales, entre otros

2.1.1 Tema principal (O)
- **Campo:** `mxmgeo:tema`
- **Nombre en el estándar internacional:** `dcs:subject`
- **Referencia URI:** http://purl.org/dc/elements/1.1/subject
- **Descripción:** Temática principal de la capa según Norma Técnica
- **Tipo de dato:** Texto
- **Dominio de valores:** Libre
- **Repetibilidad:** Sí
- **Ejemplo:** hidrografía; cuencas

2.1.2 Grupo de datos (C)
- **Campo:** `mxmgeo:grupo_datos`
- **Nombre en el estándar internacional:** `dct:isPartOf`
- **Referencia URI:** http://purl.org/dc/terms/isPartOf
- **Descripción:** Grupo general relacionado con el contenido cartográfico
- **Tipo de dato:** Texto
- **Dominio de valores:** Libre
- **Repetibilidad:** No
- **Ejemplo:** Atlas Hidrológico Nacional

2.1.3 Frecuencia de mantenimiento (C)
- **Campo:** `mxmgeo:frecuencia_mantenimiento`
- **Nombre en el estándar internacional:** `dct:accrualPeriodicity`
- **Referencia URI:** http://purl.org/dc/terms/accrualPeriodicity
- **Descripción:** Frecuencia de actualización del conjunto de datos
- **Tipo de dato:** Texto
- **Dominio de valores:** DCMI Periodicity / diaria, mensual, anual
- **Repetibilidad:** No
- **Ejemplo:** anual

2.1.4 Estructura de datos (C)
- **Campo:** `mxmgeo:tipo_dato_espacial`
- **Nombre en el estándar internacional:** `gmd:MD_SpatialRepresentationTypeCode`
- **Referencia URI:** Schema Documentation for gmd
- **Descripción:** Tipo de representación espacial
- **Tipo de dato:** Texto
- **Dominio de valores:** vectorial, cuadriculada / raster, tabla de texto, TIN, modelo estéreo, video
- **Repetibilidad:** No
- **Ejemplo:** vectorial

2.1.5 Tipo de geometría (C)
- **Campo:** `mxmgeo:tipo_geometria`
- **Nombre en el estándar internacional:** `gmd:MD_GeometricObjectTypeCode`
- **Referencia URI:** Schema Documentation for gmd
- **Descripción:** Tipo de geometría
- **Tipo de dato:** Texto
- **Dominio de valores:** punto, línea o polígono
- **Repetibilidad:** Sí
- **Ejemplo:** Polígono

2.1.6 Tamaño del archivo (C)
- **Campo:** `mxmgeo:tamano_archivo`
- **Nombre en el estándar internacional:** `dcat:byteSize`
- **Referencia URI:** Vocabulario del catálogo de datos (DCAT) - Versión 3
- **Descripción:** Tamaño del archivo en bytes/MB
- **Tipo de dato:** Número
- **Dominio de valores:** >= 0
- **Repetibilidad:** No
- **Ejemplo:** 45.2 MB

2.1.7 Formato (C)
- **Campo:** `mxmgeo:formato`
- **Nombre en el estándar internacional:** `md:MD_Format`
- **Referencia URI:** Schema Documentation for gmd
- **Descripción:** Indica el formato en que el recurso geoespacial está disponible
- **Tipo de dato:** Texto
- **Dominio de valores:** GeoJSON, GPKG, CSV, XLSX, SHP, TIFF
- **Repetibilidad:** Sí
- **Ejemplo:** GeoJSON, GPKG

2.1.8 Fecha de referencia (O)
- **Campo:** `mxmgeo:fecha_referencia`
- **Nombre en el estándar internacional:** `gmd:EX_TemporalExtent`
- **Referencia URI:** Schema Documentation for gmd
- **Descripción:** Fecha o periodo de referencia del contenido
- **Tipo de dato:** Fecha
- **Dominio de valores:** ISO 8601 - YYYY-MM-DD/YYYY-MM-DD
- **Repetibilidad:** No
- **Ejemplo:** 2024-01-01/2024-12-31

2.1.9 Coordenadas máximas y mínimas (O)
- **Campo:** `mxmgeo:coord_min_max`
- **Nombre en el estándar internacional:** `gmd:EX_GeographicBoundingBox`
- **Referencia URI:** Schema Documentation for gmd
- **Descripción:** Extensión geográfica (minlon, minlat, maxlon, maxlat)
- **Tipo de dato:** Coordenadas
- **Dominio de valores:** 4 números decimales en WGS84
- **Repetibilidad:** No
- **Ejemplo:** -99.1, 19.4, -98.9, 19.6

2.1.10 Sistema de referencia (C)
- **Campo:** `mxmgeo:srid`
- **Nombre en el estándar internacional:** `gmd:referenceSystemInfo`
- **Referencia URI:** NIEM 2.1 gmd:MD_ReferenceSystem
- **Descripción:** Sistema de referencia espacial
- **Tipo de dato:** Texto
- **Dominio de valores:** Código EPSG
- **Repetibilidad:** No
- **Ejemplo:** EPSG:4326

2.1.11 Linaje (O)
- **Campo:** `mxmgeo:linaje`
- **Nombre en el estándar internacional:** `gmd:LI_Lineage`
- **Referencia URI:** Schema Documentation for gmd
- **Descripción:** Descripción del proceso de generación
- **Tipo de dato:** Texto
- **Dominio de valores:** Libre
- **Repetibilidad:** No
- **Ejemplo:** Integración a partir de ortofotos 2024 e INEGI

2.1.12 Detalle de entidades y atributos (C)
- **Campo:** `mxmgeo:detalle_atributos`
- **Nombre en el estándar internacional:** `gmd:contentInfo`
- **Referencia URI:** NIEM 3.1 gmd:contentInfo
- **Descripción:** Número de entidades/atributos y su descripción
- **Tipo de dato:** Texto
- **Dominio de valores:** Libre
- **Repetibilidad:** No
- **Ejemplo:** 10 capas; 45 atributos

## A2.2 Instituciones

Instituciones y colectivos responsables de la generación de información científica, técnica o académica. Incluye:

- Universidades y centros de educación superior  
- Centros de investigación especializados  
- Organismos públicos y dependencias gubernamentales  
- Organismos privados y asociaciones civiles  
- Redes y consorcios científicos

2.2.1 Nombre corto de la entidad productora (O)

- **Campo:** `mxmprd:institucion_id`  
- **Nombre en el estándar internacional:** `schema:name`  
- **Referencia URI:** https://schema.org/name  
- **Descripción:** Nombre común o abreviado de la institución  
- **Tipo de dato:** Texto  
- **Repetibilidad:** No  
- **Ejemplo:** CGeo

2.2.2 País de origen de la entidad productora (O)

- **Campo:** `mxmprd:pais`  
- **Nombre en el estándar internacional:** `dct:spatial`  
- **Referencia URI:** http://purl.org/dc/terms/spatial  
- **Descripción:** País originario de la institución  
- **Tipo de dato:** Código  
- **Repetibilidad:** No  
- **Ejemplo:** MX

2.2.3 Estado de la entidad productora (C)

- **Campo:** `mxmprd:estado`  
- **Nombre en el estándar internacional:** `dct:spatial`  
- **Referencia URI:** http://purl.org/dc/terms/spatial  
- **Descripción:** Entidad federativa / estado o provincia  
- **Tipo de dato:** Texto  
- **Repetibilidad:** No  
- **Ejemplo:** Ciudad de México

2.2.4 Municipio de la entidad productora (C)

- **Campo:** `mxmprd:municipio`  
- **Nombre en el estándar internacional:** `dct:spatial`  
- **Referencia URI:** http://purl.org/dc/terms/spatial  
- **Descripción:** Municipio o equivalente  
- **Tipo de dato:** Texto  
- **Repetibilidad:** No  
- **Ejemplo:** Coyoacán

2.2.5 Localidad de la entidad productora (C)

- **Campo:** `mxmprd:localidad`  
- **Nombre en el estándar internacional:** `dct:spatial`  
- **Referencia URI:** http://purl.org/dc/terms/spatial  
- **Descripción:** Localidad o equivalente  
- **Tipo de dato:** Texto  
- **Repetibilidad:** No  
- **Ejemplo:** Ciudad Universitaria

2.2.6 Colonia de la entidad productora (C)

- **Campo:** `mxmprd:colonia`  
- **Nombre en el estándar internacional:** `dct:spatial`  
- **Referencia URI:** http://purl.org/dc/terms/spatial  
- **Descripción:** Colonia, barrio o comunidad  
- **Tipo de dato:** Texto  
- **Repetibilidad:** No  
- **Ejemplo:** Copilco

2.2.7 Dirección/Domicilio de la entidad productora (C)

- **Campo:** `mxmprd:direccion`  
- **Nombre en el estándar internacional:** `schema:address`  
- **Referencia URI:** https://schema.org/address  
- **Descripción:** Dirección física  
- **Tipo de dato:** Texto  
- **Repetibilidad:** No  
- **Ejemplo:** Av. Universidad 3000

2.2.8 Dependencia superior (Opc)

- **Campo:** `mxmprd:dependencia_superior`  
- **Nombre en el estándar internacional:** `dct:isPartOf`  
- **Referencia URI:** http://purl.org/dc/terms/isPartOf  
- **Descripción:** Entidad madre o red a la que pertenece  
- **Tipo de dato:** Texto  
- **Repetibilidad:** No  
- **Ejemplo:** SECTEI → CentroGeo


## A2.3 Producción Académica

Materiales textuales, gráficos, visuales y sonoros generados en procesos de investigación, docencia o difusión científica. Incluye:

- Publicaciones académicas: artículos, capítulos de libro, libros completos  
- Trabajos de grado: tesis, tesinas, disertaciones  
- Reportes y documentos técnicos: informes, manuales, guías, normas, patentes  
- Material de divulgación: infografías, presentaciones, boletines, pósters  
- Recursos visuales: fotografías, escaneos, animaciones científicas, simulaciones, videos  
- Recursos sonoros: grabaciones de campo, entrevistas, podcasts científicos

2.3.1 Entidad responsable editorial (C)

- **Campo:** `mxmpub:editor`  
- **Nombre en el estándar internacional:** `dc:editor`  
- **Referencia URI:** http://purl.org/dc/elements/1.1/publisher  
- **Descripción:** Persona o institución responsable de edición/compilación  
- **Tipo de dato:** Texto  
- **Repetibilidad:** Sí  
- **Ejemplo:** Ana Pérez (Ed.)

2.3.2 Tipo de acceso al recurso (O)

- **Campo:** `mxmpub:disponibilidad_acceso`  
- **Nombre en el estándar internacional:** `dct:accessRights`  
- **Referencia URI:** http://purl.org/dc/terms/accessRights  
- **Descripción:** Condiciones de uso o restricciones  
- **Tipo de dato:** Texto  
- **Dominio de valores:** abierto, restringido, embargo, cerrado  
- **Repetibilidad:** No  
- **Ejemplo:** abierto

2.3.3 Evento académico (C)

- **Campo:** `mxmpub:evento`  
- **Nombre en el estándar internacional:** `schema:event`  
- **Referencia URI:** https://schema.org/Event  
- **Descripción:** Congreso, seminario o encuentro donde fue presentado  
- **Tipo de dato:** Texto  
- **Repetibilidad:** No  
- **Ejemplo:** Congreso Nacional de Ciencia 2025

2.3.4 Acceso al recurso (O)

- **Campo:** `mxmpub:acceso`  
- **Nombre en el estándar internacional:** `dct:accessRights`  
- **Referencia URI:** http://purl.org/dc/terms/accessRights  
- **Descripción:** Nivel de apertura o restricción  
- **Tipo de dato:** Texto  
- **Dominio de valores:** abierto, restringido  
- **Repetibilidad:** No  
- **Ejemplo:** abierto

2.3.5 Financiamiento (C)

- **Campo:** `mxmpub:financiamiento`  
- **Nombre en el estándar internacional:** `dct:isPartOf`  
- **Referencia URI:** http://purl.org/dc/terms/isPartOf  
- **Descripción:** Identifica proyecto o apoyo económico  
- **Tipo de dato:** Texto  
- **Repetibilidad:** No  
- **Ejemplo:** CONACYT-2025-0012

2.3.6 Citación recomendada (Opc)

- **Campo:** `mxmpub:cita`  
- **Nombre en el estándar internacional:** `dc:bibliographicCitation`  
- **Referencia URI:** http://purl.org/dc/terms/bibliographicCitation  
- **Descripción:** Referencia estándar sugerida para citar  
- **Tipo de dato:** Texto  
- **Repetibilidad:** No  
- **Ejemplo:** García (2024). Atlas de Cuencas. UNAM.

2.3.7 Fecha de evento académico (C)

- **Campo:** `mxmpub:fecha_evento`  
- **Nombre en el estándar internacional:** `schema:startDate` / `schema:endDate`  
- **Referencia URI:** https://schema.org/startDate  
- **Descripción:** Fecha de inicio/fin del evento donde se presentó el recurso  
- **Tipo de dato:** Rango de fechas  
- **Dominio de valores:** ISO 8601 - YYYY-MM-DD/YYYY-MM-DD  
- **Repetibilidad:** No  
- **Ejemplo:** 2024-05-10/2024-05-12

## A2.4 Recursos Numéricos y Tabulares

Información estructurada en registros o tablas que permite análisis cuantitativos, estadísticos o comparativos. Ejemplos:

- Bases de datos tabulares: hojas de cálculo, CSV, JSON, bases relacionales  
- Resultados experimentales: series de datos, encuestas, mediciones  
- Datos estadísticos agregados: censos, indicadores, encuestas nacionales

2.4.1 Fecha de generación (O)

- **Campo:** `mxmtab:fecha_generacion`  
- **Nombre en el estándar internacional:** `dct:created`  
- **Referencia URI:** http://purl.org/dc/terms/created  
- **Descripción:** Fecha en que se generaron o consolidaron los datos  
- **Tipo de dato:** Fecha  
- **Ejemplo:** 2024-08-15

2.4.2 Estructura técnica de los datos (O)

- **Campo:** `mxmtab:estructura_datos`  
- **Nombre en el estándar internacional:** `dct:description`  
- **Referencia URI:** http://purl.org/dc/terms/description  
- **Descripción:** Descripción técnica de los datos (registros, variables, estructura)  
- **Tipo de dato:** Texto  
- **Ejemplo:** Tabla con 350 registros y 10 variables; CSV delimitado por coma.

2.4.3 Periodo de recolección (C)

- **Campo:** `mxmtab:periodo_recoleccion`  
- **Nombre en el estándar internacional:** `datacite:date (dateType='Collected')`  
- **Referencia URI:** https://schema.datacite.org/meta/kernel-4.5/metadata.xsd  
- **Descripción:** Periodo temporal durante el cual se recolectaron los datos  
- **Tipo de dato:** Rango de fechas  
- **Ejemplo:** 2023-01-01/2023-12-31

2.4.4 Fecha de corte de los datos (C)

- **Campo:** `mxmtab:fecha_corte`  
- **Nombre en el estándar internacional:** `datacite:date (dateType='Valid')`  
- **Referencia URI:** https://schema.datacite.org/meta/kernel-4.5/metadata.xsd  
- **Descripción:** Fecha que indica el punto final o estado de validez del conjunto de datos  
- **Tipo de dato:** Fecha  
- **Ejemplo:** 2023-12-31

2.4.5 Descripción de los datos (O)

- **Campo:** `mxmtab:descripcion_datos`  
- **Nombre en el estándar internacional:** `dct:description`  
- **Referencia URI:** http://purl.org/dc/terms/description  
- **Descripción:** Descripción del contenido y alcance de los datos  
- **Tipo de dato:** Texto  
- **Ejemplo:** Base con proyectos financiados 2015–2023; variables: institución, monto, disciplina


## A2.5 Servicios Digitales

Plataformas, aplicaciones y servicios que facilitan la consulta, visualización, descarga o interoperabilidad de datos científicos. Ejemplos:

- Servicios web geoespaciales: WMS, WFS  
- APIs: REST, GraphQL  
- Dashboards: visualizadores interactivos  
- Repositorios digitales: institucionales, temáticos o de código abierto

2.5.1 Tipo de servicio (O)

- **Campo:** `mxmsrv:servicio`  
- **Nombre en el estándar internacional:** `schema:Service`  
- **Referencia URI:** http://purl.org/dc/terms/type  
- **Descripción:** Clasificación del servicio digital o recurso web  
- **Tipo de dato:** Texto  
- **Ejemplo:** API, WMS, Dashboard

2.5.2 Versión del servicio (C)

- **Campo:** `mxmsrv:version`  
- **Nombre en el estándar internacional:** `schema:softwareVersion`  
- **Referencia URI:** https://schema.org/softwareVersion  
- **Descripción:** Versión operativa del servicio o API  
- **Tipo de dato:** Texto  
- **Ejemplo:** v2.1

2.5.3 URL del servicio (O)

- **Campo:** `mxmsrv:endpoint`  
- **Nombre en el estándar internacional:** `dcat:endpointURL`  
- **Referencia URI:** https://www.w3.org/ns/dcat#endpointURL  
- **Descripción:** Enlace principal del servicio  
- **Tipo de dato:** URI  
- **Ejemplo:** https://api.datos.gob.mx/v1

2.5.4 Documentación técnica (C)

- **Campo:** `mxmsrv:documentacion`  
- **Nombre en el estándar internacional:** `dcat:endpointDescription`  
- **Referencia URI:** https://www.w3.org/ns/dcat#endpointDescription  
- **Descripción:** Enlace a la especificación técnica o guía  
- **Tipo de dato:** URI  
- **Ejemplo:** https://api.datos.gob.mx/openapi.yaml

2.5.5 Formato de respuesta (O)

- **Campo:** `mxmsrv:formato`  
- **Nombre en el estándar internacional:** `dct:format`  
- **Referencia URI:** http://purl.org/dc/terms/format  
- **Descripción:** Tipo de dato o formato que devuelve el servicio  
- **Tipo de dato:** Texto  
- **Ejemplo:** application/json

2.5.6 Frecuencia de actualización (C)

- **Campo:** `mxmsrv:frecuencia`  
- **Nombre en el estándar internacional:** `dct:accrualPeriodicity`  
- **Referencia URI:** http://purl.org/dc/terms/accrualPeriodicity  
- **Descripción:** Periodicidad de actualización del servicio o recurso digital  
- **Tipo de dato:** Texto  
- **Ejemplo:** Mensual

2.5.7 Proveedor del servicio (O)

- **Campo:** `mxmsrv:proveedor`  
- **Nombre en el estándar internacional:** `schema:provider`  
- **Referencia URI:** https://schema.org/provider  
- **Descripción:** Institución o entidad que mantiene el servicio  
- **Tipo de dato:** Texto  
- **Ejemplo:** CentroGeo

2.5.8 Fecha de puesta en producción (O)

- **Campo:** `mxmsrv:fecha_puesta_produccion`  
- **Nombre en el estándar internacional:** `dct:available`  
- **Referencia URI:** http://purl.org/dc/terms/available  
- **Descripción:** Fecha en que el servicio o recurso digital fue publicado o activado  
- **Tipo de dato:** Fecha  
- **Ejemplo:** 2024-10-01

# Anexo A3. Vocabularios Controlados

Este anexo define los vocabularios controlados aplicables a los campos del modelo. Su función es asegurar uniformidad terminológica, validación técnica y compatibilidad con estándares internacionales.

## Convenciones aplicables:

- Los campos con vocabulario controlado deben emplear exclusivamente los términos definidos o referidos en este anexo.
- Los valores se expresan mediante notaciones oficiales y estables de los catálogos de origen.
- Cada notación debe acompañarse de una etiqueta en español para efectos de visualización.
- Las etiquetas visibles al usuario estarán en español; únicamente en exportaciones para interoperabilidad podrá añadirse una etiqueta complementaria en inglés.
- Los valores deberán cumplir las reglas de formato establecidas por su vocabulario.
- Los catálogos internos son responsabilidad de la entidad administradora del modelo.


## Criterios y vocabularios por campo

**licencia**

- **Definición:** Tipo de licencia o condiciones de uso del recurso.  
- **Vocabulario:** SPDX / CC  
- **Tipo de dato:** Código  
- **Formato:** Código SPDX o URL oficial de licencia  
- **Ejemplo correcto:** `CC-BY-4.0`  
- **Ejemplo incorrecto:** `CreativeCommonsFree`



**fecha**

- **Definición:** Fecha de referencia del recurso o del evento asociado.  
- **Formato válido:**  
  - Fecha: `YYYY-MM-DD`  
  - Fecha-hora: `YYYY-MM-DDThh:mm:ss±hh:mm`  
  - Intervalo: `YYYY-MM-DD/YYYY-MM-DD`  
- **Ejemplos válidos:**  
  - `2025-11-11`  
  - `2024-01-01/2024-12-31`  
- **Ejemplo incorrecto:** `noviembre 11, 2025`


**idioma**

- **Definición:** Idioma principal en que está expresado el recurso.  
- **Vocabulario:** ISO 639-1  
- **Tipo de dato:** Código (2 letras)  
- **Ejemplo correcto:** `es`  
- **Ejemplo incorrecto:** `Español`

**perfil temático**

- **Definición:** Clasificación temática a la que pertenece el recurso.  
- **Vocabulario:** Catálogo controlado  
- **Tipo de dato:** Texto  
- **Ejemplo correcto:** `medio_ambiente`  
- **Ejemplo incorrecto:** `tema_medioambiente`



**cobertura espacial**

- **Definición:** Área geográfica cubierta por el recurso.  
- **Vocabulario:** ISO 3166 / UN M49 / BBOX  
- **Tipo de dato:** Código o coordenadas  
- **Ejemplo correcto:** `MX`  
- **Ejemplo incorrecto:** `México`


**pais**

- **Definición:** Código del país de la institución responsable.  
- **Vocabulario:** ISO 3166-1 alfa-2  
- **Tipo de dato:** Código  
- **Ejemplo correcto:** `MX`  
- **Ejemplo incorrecto:** `Mexico`


**disponibilidad_acceso**

- **Definición:** Condiciones de acceso al recurso.  
- **Vocabulario:** abierto, restringido, embargo, cerrado  
- **Ejemplo correcto:** `abierto`  
- **Ejemplo incorrecto:** `público`


**acceso**

- **Definición:** Nivel de apertura o restricción del recurso.  
- **Vocabulario:** abierto, restringido  
- **Ejemplo correcto:** `restringido`  
- **Ejemplo incorrecto:** `cerrado`



**frecuencia_mantenimiento**

- **Definición:** Periodicidad con la que se actualizan los datos.  
- **Vocabulario:** DCMI Periodicity  
- **Valores:** diaria, mensual, anual  
- **Ejemplo correcto:** `anual`  
- **Ejemplo incorrecto:** `cada año`


**estructura de datos**

- **Definición:** Tipo de representación espacial.  
- **Vocabulario:** ISO 19115  
- **Valores:** vectorial, cuadriculada/raster, tabla de texto, TIN, modelo estereoscópico, video  
- **Ejemplo correcto:** `vectorial`  
- **Ejemplo incorrecto:** `GeoJSON`


**tipo_geometria**

- **Definición:** Tipo de geometría utilizada en el recurso.  
- **Valores válidos:** punto, línea o polígono  
- **Ejemplo correcto:** `polígono`  
- **Ejemplo incorrecto:** `área`


**formato**

- **Definición:** Formato en que está disponible el recurso.  
- **Valores válidos:** GeoJSON, GPKG, CSV, XLSX, SHP, TIFF  
- **Ejemplo correcto:** `GeoJSON`  
- **Ejemplo incorrecto:** `geojsonfile`


**coordenadas máximas y mínimas**

- **Definición:** Extensión geográfica en orden: minlon, minlat, maxlon, maxlat.  
- **Formato válido:**  
  - Texto: `-99.1, 19.4, -98.9, 19.6`  
  - JSON: `{"bbox":[-99.1,19.4,-98.9,19.6]}`  
- **Ejemplo incorrecto:** `19.4, -99.1, 19.6, -98.9`


**srid**

- **Definición:** Sistema de referencia espacial usado en el recurso.  
- **Vocabulario:** Código EPSG  
- **Ejemplo correcto:** `EPSG:4326`  
- **Ejemplo incorrecto:** `latlon`


## A3.1 Documentación Multilingüe

Se recomienda incluir metadatos en:

- Idioma original del recurso  
- Español (si no es el idioma original)  
- Inglés (opcional para visibilidad internacional)


## A3.2 Codificación del idioma

Todos los campos textuales multilingües deberán usar código ISO:

- `es` → Español  
- `en` → Inglés  
- `fr` → Francés  
- `nah` → Náhuatl (ISO 639-3)


## A3.3 Campos recomendados para multilingüismo

| Campo          | ¿Requiere versión multilingüe? | Comentario técnico                             |
|----------------|-------------------------------|-------------------------------------------------|
| Título         | Sí                            | Facilita la identificación del recurso         |
| Resumen        | Sí                            | Mejora la comprensión general                  |
| Palabras clave | Sí (idealmente)               | Mejora la recuperación por buscadores          |
| Tipo de recurso| No                            | Se usa vocabulario controlado                  |
| Institución    | Opcional                      | Solo si aplica a catálogos internacionales     |
| Derechos/licencia | No                         | Identificada por URI                           |


## A3.4 Consideraciones para lenguas indígenas

- Usar el código ISO 639-3 correspondiente  
- Registrar adicionalmente:
  - `lengua_original`: Nombre completo de la lengua en español  
  - `contexto_linguistico`: Breve descripción del uso o contexto cultural
