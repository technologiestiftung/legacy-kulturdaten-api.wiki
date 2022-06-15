# `/v1/location/:locationId/accessibility`

Locations can have additional accesibility information.

> **Note**: The accessibility endpoint is a key-value store. You can not individually patch a11y fields by id but patch/delete by key using the parent endpoint.

> **Warning**: The keys are not validated by the API. Please see [frontend implementation](https://github.dev/technologiestiftung/kulturdaten-frontend/blob/main/config/accessibility.ts#L438) for a list of available keys.

## Resource

| Features                             | Yes / No |
| ------------------------------------ | -------- |
| [Allows media](./Media.md)           | No       |
| [Allows links](./Link.md)            | No       |
| [Is taggable](./Tag.md)              | No       |
| [Is translatable](./Translations.md) | No       |

```ts
interface Accessibility {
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

### **GET** `/v1/location/:locationId/accessibility`

#### Response

```json
{
  "data": {
    "id": 253,
    "type": "accessibility",
    "relations": {
      "fields": [
        {
          "attributes": {
            "type": "string",
            "key": "door.width",
            "value": "120cm"
          }
        },
        {
          "attributes": {
            "type": "string",
            "key": "door.height",
            "value": "120cm"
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
