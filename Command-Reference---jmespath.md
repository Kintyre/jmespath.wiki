# jmespath

Use a JMESpath query to extract and process elements from a JSON document. Simple extractions are comparable to spath but advanced queries can often reduce a Splunk search by removing the need for additional post-processing search commands.

## Syntax
```
jmespath "<jmespath-string>" (input=<field>)? (output=<wc-field>)? (default=<string>)?
```
## Description

Extract and pre-process data from a JSON document using the standard JMESPath query syntax If no input field is specified, then raw event will be assumed.

In addition to the default functions offered by JMESpath, the following functions were added to simplify common Splunk use cases:

| Function | Arguments | Description |
| -------- | --------- | ------------|
| `items(@)` | Object | Return a hash as a set of key,value pairs |
| `to_hash(@)` | Array | Create a hash object from a list of key,value pairs (inverse of the items() function) |
| `from_string(@)` | Any | Parse a nested JSON string into its own object|
| `unroll(@,key,value)` | Array, String, String | Creates a hash from a list of hashes with key/value pairs.  The names of the key and value fields must be passed to this function |

Syntax help and tutorials available at jmespath.org

## Examples

### Extract all the URLs from the `relatedContent` object
```
jmespath output=url "relatedContent[].url"
```

### Unroll a list of nested hashes 
Unroll a list of nested hashes into a set of fields with a custom prefix.  In this example an input like:

```
{ "config" : [ {"Name": "ip", "Value": "10.1.1.9"}, ...] }
```
Will extract a new field: cfg.ip="10.1.1.9"

Command:
```
jmespath output=cfg.* "config[] | unroll(@,'Name','Value')
```

# Extract nested JSON
Extract nested JSON from `additionalTagets` contained within an Office 365 Azure AD management event
```
jmespath output=additionalTargets "ExtendedProperties[?Name=='additionalTargets'].Value | from_string(@)"
```
