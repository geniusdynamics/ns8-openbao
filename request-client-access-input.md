# request-client-access input Schema

```txt
http://schema.nethserver.org/openbao/request-client-access-input.json
```

Role secretsclient. Record an access request of the calling module, shown to the OpenBao administrator. It grants nothing

| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                          |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :-------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Forbidden             | none                | [request-client-access-input.json](openbao/request-client-access-input.json "open original schema") |

## request-client-access input Type

`object` ([request-client-access input](request-client-access-input.md))

## request-client-access input Examples

```json
{}
```

```json
{
  "groups": [
    "kumomta-cluster"
  ]
}
```

```json
{
  "transit_engine": true
}
```

```json
{
  "transit_engine": true,
  "transit_key": "seaweedfs1"
}
```

# request-client-access input Properties

| Property                            | Type      | Required | Nullable       | Defined by                                                                                                                                                                                   |
| :---------------------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [database_engine](#database_engine) | `boolean` | Optional | cannot be null | [request-client-access input](request-client-access-input-properties-database_engine.md "http://schema.nethserver.org/openbao/request-client-access-input.json#/properties/database_engine") |
| [groups](#groups)                   | `array`   | Optional | cannot be null | [request-client-access input](request-client-access-input-properties-groups.md "http://schema.nethserver.org/openbao/request-client-access-input.json#/properties/groups")                   |
| [transit_engine](#transit_engine)   | `boolean` | Optional | cannot be null | [request-client-access input](request-client-access-input-properties-transit_engine.md "http://schema.nethserver.org/openbao/request-client-access-input.json#/properties/transit_engine")   |
| [transit_key](#transit_key)         | `string`  | Optional | cannot be null | [request-client-access input](request-client-access-input-properties-transit_key.md "http://schema.nethserver.org/openbao/request-client-access-input.json#/properties/transit_key")         |

## database_engine



`database_engine`

* is optional

* Type: `boolean`

* cannot be null

* defined in: [request-client-access input](request-client-access-input-properties-database_engine.md "http://schema.nethserver.org/openbao/request-client-access-input.json#/properties/database_engine")

### database_engine Type

`boolean`

## groups

Groups the module asks to join; the administrator decides

`groups`

* is optional

* Type: `string[]`

* cannot be null

* defined in: [request-client-access input](request-client-access-input-properties-groups.md "http://schema.nethserver.org/openbao/request-client-access-input.json#/properties/groups")

### groups Type

`string[]`

### groups Constraints

**maximum number of items**: the maximum number of items for this array is: `8`

**unique items**: all items in this array must be unique. Duplicates are not allowed.

## transit_engine

Ask for a key of the shared ns8-transit/ engine (encrypt, decrypt, read the key)

`transit_engine`

* is optional

* Type: `boolean`

* cannot be null

* defined in: [request-client-access input](request-client-access-input-properties-transit_engine.md "http://schema.nethserver.org/openbao/request-client-access-input.json#/properties/transit_engine")

### transit_engine Type

`boolean`

## transit_key

Transit key asked for: default the module ID. A restored or cloned module asks for the key of the original module; the administrator decides

`transit_key`

* is optional

* Type: `string`

* cannot be null

* defined in: [request-client-access input](request-client-access-input-properties-transit_key.md "http://schema.nethserver.org/openbao/request-client-access-input.json#/properties/transit_key")

### transit_key Type

`string`

### transit_key Constraints

**maximum length**: the maximum number of characters for this string is: `64`

**pattern**: the string must match the following regular expression:&#x20;

```regexp
^([a-z][a-z0-9-]{0,62}[0-9])?$
```

[try pattern](https://regexr.com/?expression=%5E\(%5Ba-z%5D%5Ba-z0-9-%5D%7B0%2C62%7D%5B0-9%5D\)%3F%24 "try regular expression with regexr.com")
