In this document an informal description will be provided of how an Apache Avro schema is generated from a SHACL shapes graph.

## Versions
- [XSD 1.1](https://www.w3.org/XML/Schema#dev)
- [Avro 1.11.0](https://avro.apache.org/docs/current/spec.html)
- [SHACL](https://www.w3.org/TR/shacl/)

## Transformation specification

### Root node shape
Since Avro schemas are trees, they have a root. It is therefore necessary to indicate what node shape represents this root. Currently, this is done by adding a `rdfs:comment` with value `"RootObject"`.

##### Notes
- There is exactly one node shape marked as root.
- Node shapes, property shapes and in fact all statements that do not belong to any subgraph of the root node shape will be ignored.
- Populating entities recursively in a tree where there's circular references between node shapes would result in an infinite recursion depth, causing the program to never complete. For this reason, any second or later time an entity is encountered, a reference to it is [TODO]

[TODO] Refactor: not everything here relates to root.

### Type mappings

#### Primitive types

| XSD | Avro | Notes |
|:---|:---|:---|
| `xsd:boolean` | `boolean` | |
| `xsd:int` | `int` | |
| `xsd:float` | `float` | |
| `xsd:long` | `long` | |
| `xsd:double` | `double` | |
| `xsd:decimal` | `bytes` | |
| `xsd:string` | `string` | |

##### Notes
- `xsd:int` is a 32 bit signed integer, which we assume to be enough and more desirable than `xsd:integer` which has a more mathematical definition.

### Node shapes

| SHACL | Avro | Notes |
|:---|:---|:---|
| `sh:NodeShape` <br/>&ensp;&ensp;`sh:in` | `enum` | |
| &ensp;&ensp;`sh:property` | `record` | |

Further information on how to construct these types follows below.

##### Notes
* There's either exactly one statement with predicate `sh:in`, or at least one with predicate `sh:property`, but not both.

#### Inheritance
Using `sh:and` one can specify a list of node shapes from which to, recursively, inherit properties. As soon as there is no `sh:and` left to follow, the recursion bottoms out.

##### Notes
* `rdfs:subClassOf` is not supported.
* At most one `sh:and` statement is expected.

#### Enumerations
Each stated individual in the list value of the `sh:in` statement becomes an enum symbol.

<table>
<tr>
<td>SHACL</td>
<td>Avro</td>
<td>Example</td>
</tr>
<tr>
<td><code>sh:NodeShape</code></td>
<td><code>enum</code></td>
<td></td>
</tr>
<tr>
<td>&ensp;&ensp;<code>sh:targetClass</code></td>
<td>&ensp;&ensp;<code>name</code></td>
</td><td>
</tr>
<tr>
<td>&ensp;&ensp;<code>sh:in</code></td>
<td>&ensp;&ensp;type</td>
<td>

```json
{
  "type": "enum",
  "name": "Suit",
  "symbols": ["SPADES", "DIAMONDS", "CLUBS", "HEARTS"]
}
```

</td>
</tr>
</table>



{
  "type": "enum",
  "name": "Suit",
  "symbols" : ["SPADES", "HEARTS", "DIAMONDS", "CLUBS"]
}


#### Records
If a statement about the node shape has predicate `sh:in`, we map the node shape onto Avro' enum type.


#### Property shapes


| Avro | XSD | Notes |
|:---|:---|:---|
| fixed |  | |
| string ([conforming to iso 8601](https://en.wikipedia.org/wiki/ISO_8601))| [xsd:dateTime]() | it is possible to map these <br> to avro int/long with logical type  <br>"timestamp-millis" or  "timestamp-micros". we have found <br> this leads to much confusion among developers,<br> so we recommend mapping to iso format (string) |
|| [xsd:time]() | |
|| [xsd:date]() | |
|| [xsd:anyURI]() | |

## Complex Types

| Avro | SHACL | Notes |
|:---|:---|:---|
| Record | `sh:NodeShape` | |
| &ensp;&ensp;name | `sh:targetClass` | | 
| &ensp;&ensp;field | `sh:property` | |
| &ensp;&ensp;&ensp;&ensp;type | [`sh:node`](http://www.w3.org/ns/shacl#node) | if type is complex |
|  | [`sh:datatype`](http://www.w3.org/ns/shacl#datatype) | if type is primitive |
|type= union ( null, * | [sh:minCount](http://www.w3.org/ns/shacl#minCount) | if <1 otherwise not supported|
| type = array | [sh:maxCount](http://www.w3.org/ns/shacl#maxCount) | if maxCount > 1 only supports cardinality of  *|
| name of field| [sh:path](http://www.w3.org/ns/shacl#path) | |
| enum | [sh:in](http://www.w3.org/ns/shacl#in) | |
|add fields|[sh:and](http://www.w3.org/ns/shacl#and)|Apply all sh:properties <br> in the target (range) of the target shape|

### Cardinality
<table>
<tr>
<td>SHACL</td>
<td>Avro</td>
<td>Example</td>
</tr>
<tr>
<td>1…1</td>
<td>type</td>
<td>

```json
{ "type": "boolean" }
```

</td>
</tr>
<tr>
<td>0…1</td>
<td><code>union</code> of <code>null</code> and type</td>
<td>

```json
{ "type": [ "null", "string" ] }
```

</td>
</tr>
<tr>
<td>1…*</td>
<td><code>array</code> of type</td>
<td>

```json
{
    "type": "array",
    "items" : "int"
}
```


</td>
</tr>
<tr>
<td>1…*</td>
<td><code>union</code> of <code>null</code> and <code>array</code> of type</td>
<td>

```json
{
    "type": [
        "null", {
            "type" : "array",
            "items" : "Person"
        }
    ]
}
```

</td>
</tr>





</table>


## Logical Types



