# transit Schema

```txt
http://schema.nethserver.org/openbao/provision-client-output.json#/properties/transit
```

Transit token: entity alias = key name, policy ns8-client-transit. null without the transit engine

| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                    |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :-------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [provision-client-output.json\*](openbao/provision-client-output.json "open original schema") |

## transit Type

`object` ([Details](provision-client-output-properties-transit.md))

# transit Properties

| Property                          | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                           |
| :-------------------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [key](#key)                       | `string`  | Required | cannot be null | [provision-client output](provision-client-output-properties-transit-properties-key.md "http://schema.nethserver.org/openbao/provision-client-output.json#/properties/transit/properties/key")                       |
| [wrapped_token](#wrapped_token)   | `string`  | Required | cannot be null | [provision-client output](provision-client-output-properties-transit-properties-wrapped_token.md "http://schema.nethserver.org/openbao/provision-client-output.json#/properties/transit/properties/wrapped_token")   |
| [wrap_ttl](#wrap_ttl)             | `integer` | Required | cannot be null | [provision-client output](provision-client-output-properties-transit-properties-wrap_ttl.md "http://schema.nethserver.org/openbao/provision-client-output.json#/properties/transit/properties/wrap_ttl")             |
| [token_policies](#token_policies) | `array`   | Required | cannot be null | [provision-client output](provision-client-output-properties-transit-properties-token_policies.md "http://schema.nethserver.org/openbao/provision-client-output.json#/properties/transit/properties/token_policies") |

## key



`key`

* is required

* Type: `string`

* cannot be null

* defined in: [provision-client output](provision-client-output-properties-transit-properties-key.md "http://schema.nethserver.org/openbao/provision-client-output.json#/properties/transit/properties/key")

### key Type

`string`

## wrapped_token

Response-wrapping token of the transit token: single use, unwrap at once

`wrapped_token`

* is required

* Type: `string`

* cannot be null

* defined in: [provision-client output](provision-client-output-properties-transit-properties-wrapped_token.md "http://schema.nethserver.org/openbao/provision-client-output.json#/properties/transit/properties/wrapped_token")

### wrapped_token Type

`string`

## wrap_ttl



`wrap_ttl`

* is required

* Type: `integer`

* cannot be null

* defined in: [provision-client output](provision-client-output-properties-transit-properties-wrap_ttl.md "http://schema.nethserver.org/openbao/provision-client-output.json#/properties/transit/properties/wrap_ttl")

### wrap_ttl Type

`integer`

## token_policies



`token_policies`

* is required

* Type: `string[]`

* cannot be null

* defined in: [provision-client output](provision-client-output-properties-transit-properties-token_policies.md "http://schema.nethserver.org/openbao/provision-client-output.json#/properties/transit/properties/token_policies")

### token_policies Type

`string[]`
