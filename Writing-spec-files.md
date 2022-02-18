This is a detailed reference on how to write `.spec.toml` files to specify how `confcheck` will verify specific configuration files.

## Metadata

Each spec file must contain a metadata section that provides information needed to understand the configuration files processed.

Fields:
* `format`: 
  - `json`: JSON format - https://www.json.org/json-en.html
  - `toml`: TOML format - https://toml.io/en/
  - `yaml`: YAML format - https://yaml.org/
  - `Typesafe config`: SCALA file configuration format - https://pureconfig.github.io/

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

* Strings:
  - `string`: Simple string, with no restrictions
  - `string[m]`: string with at most `m` characters
  - `string[n:m]`: string with at least `n` and at most `m` characters
  - `[]string`: array of string values
* `boolean`: `true` or `false`
* `switch`: `on` or `off`
* Integers:
  - `int`: Simple integer value, with no restrictions
  - `int[n:m]`: `n` to `m` int value 
* URIs
  - `uri`: simple URI of the form `path ["?" query] ["#" fragment]`
  - `uri<mongo>`: MongoDB URI of the form: `mongodb://[username:password@]host1[:port1][,...hostN[:portN]][/[defaultauthdb][?options]]`
  - `uri<libvirt>`:
  - `uri<https>`: Secure URI of the form: `https ":" ["//" authority] path ["?" query] ["#" fragment]`
* Files
  - `file`: simple file path
  - `file<user>`: simple file path owned by the specified user
  - `file<user:rwx>`: file that is accessible by the user with permissions specified. Permissions can be specified using one of the following:
    * Absolute: e.g. `0333`
    * Symbolic: e.g. `r-x` - https://docs.oracle.com/cd/E19504-01/802-5750/6i9g464pv/index.html
* Directory
  - `dir`: simple directory path
  - `dir<user>`: directory owned by the specified user
  - `dir<user:rwx>`: directory whose contents are accessible by the user with permissions specified. Permissions can be specified using one of the following:
    * Absolute: e.g. `0333`
    * Symbolic: e.g. `r-x` - https://docs.oracle.com/cd/E19504-01/802-5750/6i9g464pv/index.html
* Duration //TODO: Check lib name in scala
  - `duration[min:max]`: specify min and max time aligned with the units applicable to the functionality of concern.
* Regular expressions: `regex<..>`
  - `regex<..>`: Validating against the regex specified  
  - `regex<ipv4>`: Validating against `(([0-9]|[1-9][0-9]|1[0-9][0-9]|2[0-4][0-9]|25[0-5])\\.){3}([0-9]|[1-9][0-9]|1[0-9][0-9]|2[0-4][0-9]|25[0-5])`
  - `regex<ipv6>`: Validating against `((([0-9a-fA-F]){1,4})\\:){7}([0-9a-fA-F]){1,4}`
* Size
  - `size[min: max]`: Size demarcations in terms of values specified
* Hostname
 - Can be a domain name or an ip address
* Port
 - Port numbers range from 0 to 65535, hence an int value between the said range
* Timezone
 - Timezone format e.g. UTC, GMT




### Complex types