# `/v1/location`

Every organizer may have one ore more locations in which they make a cultural offer. Locations differ from the other main entities as it is a polymorphic type. A location can either be a [`VirtualLocation`](./VirtualLocation.md) or a [`PhysicalLocation`](./PhysicalLocation.md). The index endpoint may though return both types in an mixed array.

> **Note**: due to the location being polymorphic you will need to pass in a specific `type` during creation.

## Resource

| Features                             | Yes / No |
| ------------------------------------ | -------- |
| [Allows media](./Media.md)           | Yes      |
| [Allows links](./Link.md)            | Yes      |
| [Is taggable](./Tag.md)              | Yes      |
| [Is translatable](./Translations.md) | Yes      |

```ts
interface Location = {
  id: string;
  type: "virtuallocation" | "physicallocation";
  attributes: (VirtualLocation["attributes"] | PhysicalLocation["attributes"]) & {
    status: "draft" | "published";
    createdAt: string;
    updatedAt: string;
  };
  relations: (VirtualLocation["relations"] | PhysicalLocation["relations"]) & {
    organizer?: Organizer;
    links?: Link[];
    media?: Media[];
    tags?: Tag[];
  };
}
```

## Routes

| Parameters | Values                                       |
| ---------- | -------------------------------------------- |
| `sort`     | `createdAt`, `updatedAt`, `name`             |
| `include`  | `*`, `organizer`, `address`, `media`, `tags` |
| `filter`   | `status=published`, `status=draft`           |

### **GET** `/v1/location`

#### Response

```json
{
  "data": [
    {
      "id": "cku6t58i1007a19k24kwf26xt",
      "type": "physicallocation",
      "attributes": {
        "status": "draft",
        "createdAt": "2021-06-05T04:25:07.487+00:00",
        "updatedAt": "2021-09-30T10:41:42.235+00:00"
      },
      "relations": {
        "address": {
          "id": 263,
          "type": "address",
          "attributes": {
            "street1": "Schöneberger Straße 23A",
            "street2": null,
            "city": "Berlin",
            "zipCode": "10963"
          }
        },
        "translations": [
          {
            "id": 1,
            "type": "locationtranslation",
            "attributes": {
              "language": "de",
              "name": "Berlin Story Bunker",
              "description": "Laborum optio possimus rem voluptates voluptatem voluptas voluptatem nobis ipsa. Ab dolor reiciendis cupiditate dolorem voluptatem voluptates expedita quisquam autem. Qui dolorem quod distinctio. Quia qui ea eveniet repellat."
            }
          }
        ]
      }
    },
    {
      "id": "cku6t58io007b19k2am515lir",
      "type": "virtuallocation",
      "attributes": {
        "url": "https://wilhelm.ch",
        "status": "published",
        "createdAt": "2021-06-05T11:43:06.740+00:00",
        "updatedAt": "2021-09-30T10:41:42.249+00:00"
      },
      "relations": {
        "translations": [
          {
            "id": 2,
            "type": "locationtranslation",
            "attributes": {
              "language": "de",
              "name": "Forum Willy Brandt Berlin",
              "description": "Quaerat quod repudiandae et vitae. Veniam consequatur repudiandae repudiandae earum dolorum. Laboriosam ipsa itaque ea repellendus ex."
            }
          }
        ]
      }
    }
  ],
  "links": {
    "self": "http://beta.api.kulturdaten.berlin/v1/location/",
    "first": "http://beta.api.kulturdaten.berlin/v1/location/?page=1",
    "prev": null,
    "next": null,
    "last": "http://beta.api.kulturdaten.berlin/v1/location/?page=1"
  },
  "meta": {
    "pages": {
      "total": 265,
      "perPage": 1000,
      "currentPage": 1,
      "lastPage": 1
    },
    "language": "de"
  }
}
```

### **POST** `/v1/location`

> **Important**: You will need to send along a `type` (`virtuallocation` or `physicallocation`) during creation, to make sure validation works.

#### Request

```json
{
  "type": "virtuallocation",
  "attributes": {
    "name": "A new virtual location",
    "url": "https://meet.google.com"
  },
  "relations": {
    "links": ["http://organization.org"]
  }
}
```

#### Response

```json
{
  "data": {
    "id": "cku6zlioi00on08tdfvo993na",
    "type": "virtuallocation",
    "attributes": {
      "url": "https://meet.google.com",
      "createdAt": "2021-09-30T13:42:19.602+00:00",
      "updatedAt": "2021-09-30T13:42:19.602+00:00"
    },
    "relations": {
      "translations": [
        {
          "id": 263,
          "type": "locationtranslation",
          "attributes": {
            "language": "de",
            "name": "A new virtual location",
            "description": null
          }
        }
      ],
      "links": [
        {
          "id": 191,
          "type": "link",
          "attributes": {
            "url": "http://organization.org"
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
