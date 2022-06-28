In this document an informal description will be provided of how an Apache Avro schema is generated from a SHACL shapes graph.

## Versions
- [XSD 1.1](https://www.w3.org/XML/Schema#dev)
- [Avro 1.11.0](https://avro.apache.org/docs/current/spec.html)
- [SHACL](https://www.w3.org/TR/shacl/)

## Mapping

### Root Object
Since Avro schemas are trees, they have a root. It is therefore necessary to indicate what node shape represents this root. Currently, this is done by adding a `rdfs:comment` with value `"RootObject"`.

## Assumptions and limitations
- Statements that have nothing to do with the root node shape are ignored. [TODO: This can be stated more precisely.]
- To eliminate unec

Populating entities recursively in a tree where there's circular references between node shapes would result in an infinite recursion depth, causing the program to never complete. For this reason, any second or later time an entity is encountered, a reference to it is 

## Primitive Types
Reference:
* [Avro](https://avro.apache.org/docs/current/spec.html#schema_primitive)
* [XSD Language 1.1](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html)

| Avro | XSD | Notes |
|:---|:---|:---|
| `null` | n/a | | not supported |
| `boolean` | `xsd:boolean` | |
| `int` | `xsd:int` | |
| `float` | `xsd:float` | |
| `long` | `xsd:long` | |
| `double` | `xsd:double` | |
| `bytes`<br />(logical type: `decimal`) | `xsd:decimal` | |
| `string` | `xsd:string` | |

## Complex Types
| Avro | XSD | Notes |
|:---|:---|:---|
| `fixed`<br />(logical type: `duration`) | `xsd:duration` | |
| string ([conforming to iso 8601](https://en.wikipedia.org/wiki/ISO_8601))| [xsd:dateTime]() | it is possible to map these <br> to avro int/long with logical type  <br>"timestamp-millis" or  "timestamp-micros". we have found <br> this leads to much confusion among developers,<br> so we recommend mapping to iso format (string) |
|| [xsd:time]() | |
|| [xsd:date]() | |
|| [xsd:anyURI]() | |

## Complex Types  [🔗](https://avro.apache.org/docs/current/spec.html#schema_complex)

| Avro | SHACL | Notes |
|:---|:---|:---|
| Record | [`sh:NodeShape`](http://www.w3.org/ns/shacl#NodeShape) | |
| &ensp;&ensp;name | [`sh:targetClass`](http://www.w3.org/ns/shacl#targetClass) | | 
| &ensp;&ensp;field | [`sh:property`](http://www.w3.org/ns/shacl#property) | |
| &ensp;&ensp;&ensp;&ensp;type | [`sh:node`](http://www.w3.org/ns/shacl#node) | if type is complex |
|  | [`sh:datatype`](http://www.w3.org/ns/shacl#datatype) | if type is primitive |
|type= union ( null, * | [sh:minCount](http://www.w3.org/ns/shacl#minCount) | if <1 otherwise not supported|
| type = array | [sh:maxCount](http://www.w3.org/ns/shacl#maxCount) | if maxCount > 1 only supports cardinality of  *|
| name of field| [sh:path](http://www.w3.org/ns/shacl#path) | |
| enum | [sh:in](http://www.w3.org/ns/shacl#in) | |
|add fields|[sh:and](http://www.w3.org/ns/shacl#and)|Apply all sh:properties <br> in the target (range) of the target shape|

## Cardinality



