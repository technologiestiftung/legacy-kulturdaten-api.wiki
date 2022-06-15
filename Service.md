# `/v1/location/:locationId/service`

Locations can have additional service information.

> **Note**: The service endpoint is a key-value store. You can not individually patch a11y fields by id but patch/delete by key using the parent endpoint.

> **Warning**: The keys are not validated by the API. Please see [frontend implementation](https://github.dev/technologiestiftung/kulturdaten-frontend/blob/main/config/arrival.ts#L56-L57) for a list of available keys.

## Resource

| Features                             | Yes / No |
| ------------------------------------ | -------- |
| [Allows media](./Media.md)           | No       |
| [Allows links](./Link.md)            | No       |
| [Is taggable](./Tag.md)              | No       |
| [Is translatable](./Translations.md) | No       |

```ts
interface Service {
  id: number;
  relations: {
    fields: [
      {
        type: "boolean" | "string" | "number" | "object";
        key: string;
        value: string;
      }
    ];
  };
}
```

## Routes

| Parameters | Values                             |
| ---------- | ---------------------------------- |
| `sort`     | `createdAt`, `updatedAt`, `name`   |
| `include`  | `*`, `offer`                       |
| `filter`   | `status=published`, `status=draft` |

### **GET** `/v1/location/:locationId/service`

#### Response

```json
{
  "data": {
    "id": 253,
    "type": "service",
    "relations": {
      "fields": [
        {
          "id": 1,
          "type": "servicefield",
          "attributes": {
            "type": "string",
            "key": "services.parking",
            "value": "[onSite,accessibleParking,bicycleParking]"
          }
        },
        {
          "id": 2,
          "type": "servicefield",
          "attributes": {
            "type": "string",
            "key": "services.publicTransport",
            "value": "U Bayerischer Platz"
          }
        },
        {
          "id": 3,
          "type": "servicefield",
          "attributes": {
            "type": "string",
            "key": "services.publicTransport.bus",
            "value": "100"
          }
        },
        {
          "id": 4,
          "type": "servicefield",
          "attributes": {
            "type": "string",
            "key": "services.publicTransport.tram",
            "value": "M2"
          }
        },
        {
          "id": 5,
          "type": "servicefield",
          "attributes": {
            "type": "string",
            "key": "services.publicTransport.sbahn",
            "value": "S3, S5"
          }
        },
        {
          "id": 6,
          "type": "servicefield",
          "attributes": {
            "type": "string",
            "key": "services.publicTransport.ubahn",
            "value": "U7"
          }
        }
      ]
    }
  },
  "meta": {
    "language": "de"
  }
}
```
