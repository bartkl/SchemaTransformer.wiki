In this document an informal description will be provided of how an Apache Avro schema is generated from a SHACL shapes graph.

## Used standards
- [XSD 1.1](https://www.w3.org/XML/Schema#dev)
- [Avro 1.11.0](https://avro.apache.org/docs/current/spec.html)
- [SHACL](https://www.w3.org/TR/shacl/)

## Transformation specification
Roughly speaking we will be mapping SHACL node shapes onto Avro records or enum schemas. There will need to be a designated root node shape to start the transformation on, which corresponds to the root of the Avro schema.

### Type mapping

#### Primitive types

| XSD | Avro | Notes |
|:---|:---|:---|
| `xsd:boolean` | `boolean` | |
| `xsd:int`<br />`xsd:integer` | `int` | |
| `xsd:float` | `float` | |
| `xsd:long` | `long` | |
| `xsd:double` | `double` | |
| `xsd:decimal` | `bytes` | annotated with logical type `decimal` |
| `xsd:string` | `string` | |
| `xsd:duration` | `fixed` | annotated with logical type `duration` |
| `xsd:dateTime`<br />`xsd:date`<br />`xsd:time`<sup>[[1]](#fn1)</sup> | `string` | conforming to [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) |

#### Node shapes

| SHACL | Avro |
|:---|:---|
| `sh:NodeShape` <br/>&ensp;&ensp;`sh:in` | `enum` |
| &ensp;&ensp;`sh:property` | `record` |

Note there's either exactly one statement with predicate `sh:in`, or at least one with predicate `sh:property`, but not both.

##### Enumerations
Each stated individual in the list value of the `sh:in` statement becomes an enum symbol.

| SHACL | Avro |
|:---|:---|
| `sh:NodeShape` | `enum` |
| &ensp;&ensp;`sh:targetClass` | &ensp;&ensp;`name` |
| &ensp;&ensp;`sh:in` | &ensp;&ensp;`symbols` |

##### Records
If there are `sh:property` statements about a node shape, it is mapped onto the Avro record type. Each of these property shapes are themselves mapped onto Avro record fields.

<table>
<tr>
<td><b>SHACL</b></td>
<td colspan="4"><b>Avro</b></td>
</tr>
<tr>
<td><code>sh:NodeShape</code></td>
<td colspan="4"><code>record</code></td>
</tr>
<tr>
<td>&ensp;&ensp;<code>sh:targetClass</code></td>
<td colspan="4">name</td>
</tr>
<tr>
<td>&ensp;&ensp;<code>sh:property</code></td>
<td colspan="4">field</td>
<tr>
<td>&ensp;&ensp;&ensp;&ensp;<code>sh:path</code></td>
<td colspan="4"><code>name</code></td>
</tr>
<tr>
<td></td>
<td><code>1....1</code></td>
<td><code>0...1</code></td>
<td><code>1...*</code></td>
<td><code>0...*</code></td>
</tr>
<tr>
<td><code>sh:node</code></td>
<td><a href="#node-shapes">Node shape</a></td>
<td rowspan="2"><code>union</code> of <code>null</code> and <code>t</code></td>
<td rowspan="2"><code>array</code> of <code>t</code></td>
<td rowspan="2"><code>union</code> of <code>array</code> of <code>t</code></td>
</tr>
<tr>
<td><code>sh:dataclass</code></td>
<td><a href="#primitive-types">Primitive</a></td>
</tr>
</table>

| SHACL | Avro schema | Avro type |
|:---|:---|
| `sh:NodeShape` | `record` |
| &ensp;&ensp;`sh:targetClass` | &ensp;&ensp;`name` |
| &ensp;&ensp;`sh:property`| &ensp;&ensp;`field` |
| &ensp;&ensp;&ensp;&ensp;`sh:path`| &ensp;&ensp;&ensp;&ensp;`name` |
| &ensp;&ensp;&ensp;&ensp;`sh:node` | &ensp;&ensp;&ensp;&ensp;`record` |
| &ensp;&ensp;&ensp;&ensp;`sh:datatype` | &ensp;&ensp;&ensp;&ensp;primitive |

##### Fields

The actual Avro type depends on the `sh:minCount` and `sh:maxCount` cardinality bounds. For this, consult [Cardinality](#Cardinality).

Let `p` be a property shape with cardinality `#(p)`, which has either `sh:node` or `sh:datatype` equal to `t`.

<table>
<tr>
<td><b>Range</b></td>
<td><b>Avro</b></td>
<td><b>Example</b></td>
</tr>
<tr>
<td><code>#(p) = 1</code></td>
<td><code>t</code></td>
<td>

```json
{ "type": "boolean" }
```

</td>
</tr>
<tr>
<td><code>#(p) = 0 ∨ #(p) = 1</code></td>
<td><code>union(null, t)</code></td>
<td>

```json
{ "type": [ "null", "string" ] }
```

</td>
</tr>
<tr>
<td><code>#(p) > 1</code></td>
<td><code>array(t)</code></td>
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
<td><code>#(p) = 0 ∨ #(p) > 1</code></td>
<td><code>union(null, array(t))</code></td>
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

### Limitations and notes
Mapping a SHACL shapes graph onto an Avro schema means transforming a graph structure into a tree. Also, both have their own peculiarities. These lead to certain implications.

#### Root node shape
Since Avro schemas are trees, they have a root. It is therefore necessary to indicate what node shape represents this root.

There must be exactly one designated root node shape.

#### Ignored statements
Any node shapes, property shapes and in fact all statements that do not belong to any subgraph of the root node shape, will be ignored.

Designating a node shape to be the root node shape is currently done by stating a `rdfs:comment` with value `"RootObject"` for it.

#### Structural loops and forward references
If there is a structural loop between node shapes, when generating Avro records from them this causes the application to hang due to infinite recursion depth. [TODO: Beter uitleggen wanneer het gebeurt. Soms is er gewoon een name beschikbaar. Ik denk dat het alleen geldt als die name being defined is. Dus als je gedurende het definen van B een verwijzing naar B wil maken, gaat het mis. " Note that forward references to named types are not permitted"

### Limited cardinality support
Avro schemas only support cardinalities of `0`, `1` and `*` (more than `1`). The mapping table shows how to deal with SHACL's finer grained cardinalities.

### Inheritance
Using `sh:and` one can specify a list of node shapes from which to, recursively, inherit properties. As soon as there is no `sh:and` left to follow, the recursion bottoms out.

Furthermore:
* At most one `sh:and` statement is expected.
* `rdfs:subClassOf` is not supported.

## Footnotes
1. <a name="fn1"></a> It is also possible to map the XSD datetime fields to Avro `int` or `long` types, annotated with logical type `timestamp-millis` or  `timestamp-micros`, but this has been found to be confusing to developers.

