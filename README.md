# Ontología EDINT de Organizaciones Públicas

[![Documentación](https://img.shields.io/badge/documentaci%C3%B3n-edint.es-blue)](https://edint.es/def/organizaciones)
![Prefijo](https://img.shields.io/badge/prefijo-edintorg-informational)
[![Licencia](https://img.shields.io/badge/licencia-CC%20BY--SA%204.0-lightgrey)](LICENSE)

La ontología de Organizaciones públicas representa el dominio de los organismos públicos (y sus organigramas) en España.
Está siendo desarrollada en el contexto del Espacio de Datos para las Infraestructuras Urbanas Inteligentes ([EDINT](https://edint.es/)).

## Propósito y alcance de la ontología (Purpose and scope of the ontology)

El propósito de esta ontología es proporcionar un vocabulario común para la representación de las organizaciones públicas en España, así como aspectos relacionados con los organigramas dentro de dichas organizaciones.
Es una actualización de una versión previa de la ontología que extendía la ontología del W3C para organizaciones (W3C Organization Ontology). Esta versión adapta esa ontología para cubrir los requisitos de EDINT. Como cambios más relevantes, elimina las clases Oficina y Unidad con función de Gestión Económica-Presupuestaria, junto con sus propiedades específicas, e incluye edintinf:Equipamiento como subclase de Sede.

## Prefijo y espacio de nombres de la ontología (Prefix and namespace)

El prefijo de esta ontología es `edintorg` y se publica bajo el espacio de nombres https://edint.es/def/organizaciones#

## Modelo conceptual de la ontología (Ontology conceptualization)

Solo incluye los nombres de las propiedades específicas de esta ontología.
![Diagrama del modelo conceptual](diagrams/diagrama.png)

## Estructura del repositorio (Repository structure)

El repositorio debe contener (al menos) las siguientes carpetas

| Carpeta | Descripción |
|--------|--------------|
| **diagrams/** | Contiene diagramas y otros recursos que representan el modelo conceptual de la ontología (por ejemplo, jerarquías de clases, relaciones). |
| **documentation/** | Contiene la documentación de la ontología y artefactos relacionados en formato HTML o dirigida a usuarios. |
| **tests/** | Contiene las pruebas para la evaluación de la ontología. |
| **kos/** | Contiene la implementación de vocabularios controlados o KOS, generalmente implementaciones SKOS en RDF.|
| **ontology/** | Contiene los archivos de implementación de la ontología en formatos como .owl, .rdf, .ttl o .jsonld |
| **requirements/** | Contiene todos los documentos utilizados para definir los requisitos de la ontología: ejemplos de datos, preguntas de competencia, requisitos funcionales, casos de uso, etc. |
| **shapes/** | Contiene las restricciones SHACL utilizadas para validar datos respecto a la ontología.  |

## Relación con ontologías anteriores (Relationship with previous ontologies)

Esta ontología sustituye a la ontología `http://vocab.linkeddata.es/datosabiertos/def/sector-publico/organizacion`, desarrollada en el proyecto OpenCityData (repositorio [opencitydata/sector-publico-organismos](https://github.com/opencitydata/sector-publico-organismos)). La ontología anterior está deprecada: sus ficheros la marcan con `owl:deprecated` e indican, término a término, el término de esta ontología que lo sustituye (`dcterms:isReplacedBy`) o el más próximo (`rdfs:seeAlso`). Su URI se mantiene por compatibilidad, pero los datos nuevos deben usar esta ontología.

Las correspondencias entre ambas ontologías están en [`alignments/ontologia-anterior.ttl`](alignments/ontologia-anterior.ttl) (`skos:exactMatch` para equivalencias exactas y `skos:closeMatch` para aproximadas).

Esta ontología es una actualización de la anterior, que a su vez sustituyó a la publicada en `http://datos.gob.es/def/sector-publico/organizacion`.

*This ontology supersedes the deprecated ontology `http://vocab.linkeddata.es/datosabiertos/def/sector-publico/organizacion`; the old one keeps its IRIs for backwards compatibility.*

## Mantenimiento del proyecto (Maintenance and evolution)

Para manejar las incidencias o mejoras sugeridas con respecto a la ontología, recomendamos seguir las guías proporcionadas en ([Issues Management](./ISSUES.md)) para generar una incidencia.

## Financiación (Funding)

Esta ontología ha sido desarrollada en el contexto del Espacio de Datos para las Infraestructuras Urbanas Inteligentes ([EDINT](https://edint.es/)). 

![Logos](./resources/EDINT_UE_V-Color.png)
