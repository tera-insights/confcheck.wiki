This is a detailed reference on how to write `.spec.toml` files to specify how `confcheck` will verify specific configuration files.

## Metadata

Each spec file must contain a metadata section that provides information needed to understand the configuration files processed.

Fields:
* `format`: 
  - `json`: JSON format - https://www.json.org/json-en.html
  - `toml`: TOML format - https://toml.io/en/
  - `yaml`: YAML format - https://yaml.org/
  - `PureConfig`: SCALA file configuration format - https://pureconfig.github.io/

## Specifying structure

The main idea in specifying structure is to mimic the tree-line structure in the configuration file in the `.spec.toml` file. 

### Compact

The compact representation used TOMLs ability to specify leaves of the structure tree as a value of the form

```
[root.node1.node2.leaf]
```

### Tree

This structure specification uses TOML writing style in which nodes are specified one at a time with sub-nodes

```
[root]

[[node1]]

[[node2]]

```


## Specifying properties

The following fields must be specified to describe properties:

* `type`: specifies the type of the property. See Section below
* `name`: short, human-readable name
* `description`: human-readable description of the property
* `default`[optional]: the default value, if property not specified. Type dependent
* `required`: `true` or `false`. If `false`, the field is optional. If `true`, the `default` value should not be specified

## Supported Types

### Simple types

Simple types are specified as a `string` value for the field `type`. Supported types are:

* `string`: Simple string, with no restrictions
* `boolean`: `true


### Complex types