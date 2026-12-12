# transit_key Schema

```txt
http://schema.nethserver.org/openbao/set-client-access-input.json#/properties/transit_key
```

Name of the transit key: default the module ID. Another module ID gives this module the key of that module, e.g. after a restore

| Abstract            | Extensible | Status         | Identifiable            | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                    |
| :------------------ | :--------- | :------------- | :---------------------- | :---------------- | :-------------------- | :------------------ | :-------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | Unknown identifiability | Forbidden         | Allowed               | none                | [set-client-access-input.json\*](openbao/set-client-access-input.json "open original schema") |

## transit_key Type

`string`

## transit_key Constraints

**maximum length**: the maximum number of characters for this string is: `64`

**pattern**: the string must match the following regular expression:&#x20;

```regexp
^([a-z][a-z0-9-]{0,62}[0-9])?$
```

[try pattern](https://regexr.com/?expression=%5E\(%5Ba-z%5D%5Ba-z0-9-%5D%7B0%2C62%7D%5B0-9%5D\)%3F%24 "try regular expression with regexr.com")
