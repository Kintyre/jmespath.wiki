# jsonformat

Reformat, validate, and/or reorder a json event or field(s)

## Syntax
```
jsonformat (indent=<int>)? (order=(undefined|preserve|sort))? (errors=<field>)? (input_mode=(json|python))? (<field> (as <field>)?)*
```
## Description
Format the body of a JSON event or named JSON field(s).
Any validation errors are reported to the field specified to the 'errors' field.

Splunk shows JSON events with color coding and nested sections can be expanded as needed.  However, in
deeply nested or highly repetitive structures opening these manually can slow you down.
Another use case is normalizing JSON representations for comparison purposes.

## Options

### `order=`

* `undefined` - no sorting or preservation of hash order will be kept. Default because JSON says hash key order is irrelevant
* `preserve` - representation order is preserved in the formatted output.  Helpful for log messages crafted in a specific order.  (This is not the default because it's slightly slower, and consumes a bit more memory.)
* `sort` - all hash keys are sorted lexicographically.   This gives a more consistent result.

### `input_mode=`
Note:  This is an unsupported feature.

By default, input is expected to be `json`.   However, this command can be used to parse `python` representation strings (literals only) which is sometimes provided by the internal logs of TAs for example.  Once the output is converted to json, other JSON specific commands can be used to manipulate the data.  


## Examples

### Redirecting the formatted string to a another field
Format a JSON string and store redirect the formatted output in a new field
```
... | jsonformat json as json_formatted
```

### Validating JSON
Validate a JSON field and show all invalid values

```
... | jsonformat myfield errors=myfield_errors
    | where myfield_errors!="none"
```

### Format and sort JSON keys
Format the body of a JSON event and sort hashes by key.  This produces a consistent or "canonical" type output.

```
... | jsonformat order=sort
```

### Comparing JSON objects
If you suspect that 2 objects are the same, but may differ in whitespace or key sort order, then use `jsonformat` to facilitate the comparison.
```
... | jsonformat order=sort a as a_sorted, b as b_sorted
    | where a_sorted!=b_sorted
    | table a_sorted b_sorted
```



## Tutorial
Additional content and run-anywhere examples are available on [[Search Examples: jsonformat]].