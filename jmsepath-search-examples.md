# Common data formats

## AWS


## Office 365 management events

Example events from a search like this:

```sourcetype="o365:management:activity" Operation="Enable Strong Authentication."```

Example JSON event (truncated for brevity)
```json
{
  "ActorIpAddress": "<null>", 
  "RecordType": 8, 
  "AzureActiveDirectoryEventType": 1, 
  "ExtendedProperties": [
    {
      "Name": "actorObjectClass", 
      "Value": "User"
    }, 
    {
      "Name": "actorUPN", 
      "Value": "john@example.com"
    }, 
    {
      "Name": "targetUPN", 
      "Value": "jane@example.com"
    }, 
    {
      "Name": "targetIncludedUpdatedProperties", 
      "Value": "[\"StrongAuthenticationRequirement\"]"
    }, 
    {
      "Name": "targetUpdatedProperties", 
      "Value": "[{\"Name\":\"StrongAuthenticationRequirement\",\"OldValue\":[],\"NewValue\":[{\"RelyingParty\":\"*\",\"State\":1,\"RememberDevicesNotIssuedBefore\":\"2018-11-08T19:37:42.7363619Z\"}]},{\"Name\":\"Included Updated Properties\",\"OldValue\":null,\"NewValue\":\"StrongAuthenticationRequirement\"}]"
    }
  ], 
  "Id": "ec50000f-32cc-40e0-820c-565abcdefe00", 
  "UserId": "john@example.com", 
  "Target": [
    {
      "ID": "User", 
      "Type": 2
    }, 
    {
      "ID": "jane@splunko365.com", 
      "Type": 5
    }
  ], 
  "CreationTime": "2018-11-08T19:37:43", 
  "Workload": "AzureActiveDirectory", 
  "Version": 1, 
  "Actor": [
    {
      "ID": "john@example.com", 
      "Type": 5
    }
  ],
  "ResultStatus": "Success", 
  "ObjectId": "jane@splunko365.com", 
  "UserKey": "1004BFDDDEABBB1F@example.com", 
  "Operation": "Enable Strong Authentication."
}
```

Observations:
1. Interesting data is under `ExtendedProperties`.  Which is a list of objects, each object has a `Name` and `Value`.  This requires several Splunk search commands to handle properly.
1. The `targetUpdatedProperties` section seems to have values of interest, but note that the content of `Values` is a nested JSON object.  (A json string instead of a JSON object, hence extra escape characters around all double quotes.)  This isn't the only occurrence of nested JSON but it's the on we're probably most interested in.  (Note that sometimes this particular field is truncated at the source, in which case the JSON is invalid and cannot be parsed this way.  This is a feature request #7)


### Extract targetUPN
The first use case is rather simple, extract the `tagetUPN` extended property
```
... | jmespath output=targetUPN "ExtendedProperties[?Name=='targetUPN'].Value"
```

### Extract all the ExtendedProperties into their own fields
```
... | jmespath output=ep.* "unroll(ExtendedProperties, 'Name', 'Value')"
```

Output:

| **field** | **value** |
|------|-----|
|ep.actorObjectClass| User |
|ep.actorUPN | john@``example.com |
|ep.targetUPN | jane@``example.com" |
|ep.targetIncludedUpdatedProperties| ["StrongAuthenticationRequirement"] |
|ep.targetUpdatedProperties| [{"Name":"StrongAuthenticationRequirement","OldValue":[],"NewValue":[{"RelyingParty":\...} |
### Extract the nested JSON
Pull out the `targetUpdatedProperties` Value and parse it
```
... | jmespath output=props "ExtendedProperties[?Name=='targetUpdatedProperties'].Value | from_string(@[0])
````
Note that the `from_string()` function is (1) a custom jmsepath function extention specific to this plugin, and (2) isn't very useful in this exact use case because whenever the search commands saves the values it has to convert the data back into JSON anyways.  So to make this truly valuable, the `from_string()` can be followed up with additional operations.  This way multiple calls to `jmespath` (or `jmespath` followed by `spath` can be avoided).

Here's an updated example that grabs the first `NewValue` from the nested JSON content:

    ... | jmespath output=new_prop_values.* "ExtendedProperties[?Name=='targetUpdatedProperties'].Value | from_string(@[0])[0].NewValue[0]"

And the output looks like this:

| **field** | **value** |
|------|-----|
| new_prop_values.RelyingParty | * |
| new_prop_values.State | 1 |
| new_prop_values.RememberDevicesNotIssuedBefore | 2018-11-08T19:37:42.7363619Z |


### Trick to extract multiple fields at once
Use a single `jmespath` command to extract multiple fields at once to avoid multiple search command executions:

    ... | jmespath output=ep.*UPN "{target:ExtendedProperties[?Name=='targetUPN'].Value|[0], actor:ExtendedProperties[?Name=='actorUPN'].Value|[0]}"

Note:  This results in `ep.targetUPN` and `ep.actorUPN`, but both are an array with a single string element.  Needs some review.


# Uses case still under development

Pardon the mess.  These use cases aren't fully developed yet.


## KVstore introspection data

Search:
```
index="_introspection" component=KVStoreServerStats 
| table _time _raw
| jmespath output=commands "items(data.metrics.commands) | to_string(@) | from_string(@) | map(&{NAME:[0], value:[1]}, @) | [?value.total>`0`] | map(&merge({NAME:NAME}, value), @)"
| rename _*error as ERROR*
```

Note that in this case, the first value "`<UNKNOWN>`" has a different set of attributes than the others.
