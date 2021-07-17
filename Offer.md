# `/v1/offer`

Organizer can create offers in any of their locations.

## Resource

```ts
interface Offer {
  id: string;
  type: "offer";
  attributes: {
    status: "draft" | "published";
    recurrenceRule: string;
    createdAt: string;
    updatedAt: string;
  };
  relations: {
    translations: [
      {
        id: number;
        type: "offertranslation";
        attributes: {
          language: "de" | "en";
          name?: string;
          description?: string;
        };
      }
    ];
    organizer?: Organizer;
    location?: Location;
    dates?: [
      {
        id: number;
        type: "offerdate";
        attributes: {
          startsAt: string;
          isManual: boolean;
        };
        relations: {
          translations: [
            {
              id: number;
              type: "offerdatetranslation";
              attributes: {
                language: "de" | "en";
                name?: string;
                description?: string;
              };
            }
          ];
        };
      }
    ];
    links?: [
      {
        id: number;
        type: "link";
        attributes: {
          url: string;
        };
      }
    ];
  };
}
```

## Routes

| Parameters | Values                             |
| ---------- | ---------------------------------- |
| `sort`     | `createdAt`, `updatedAt`, `name`   |
| `include`  | `*`, `dates`                       |
| `filter`   | `status=published`, `status=draft` |

### **GET** `/v1/offer`

#### Response

```json
{
  "data": [
    {
    "id": "ckr55j8h100b8ld52hush3u9m",
    "type": "offer",
    "attributes": {
      "status": "draft",
      "recurrenceRule": "DTSTART:20210610T181524Z\nRRULE:FREQ=DAILY;BYDAY=FR,TU,WE,SU,SA,MO,TH",
      "createdAt": "2021-05-27T10:47:17.000+02:00",
      "updatedAt": "2021-07-15T18:53:51.000+02:00"
    },
    "relations": {
      "translations": [
        {
          "id": 5,
          "type": "offertranslation",
          "attributes": {
            "language": "de",
            "name": "Wolfszeit",
            "description": null
          }
        }
      ],
      "dates": [
        {
          "id": 3,
          "type": "offerdate",
          "attributes": {
            "isManual": 1,
            "startsAt": "2021-07-16T18:39:41.000+02:00"
          },
          "relations": {
            "translations": [
              {
                "id": 3,
                "type": "offerdatetranslation",
                "attributes": {
                  "language": "de",
                  "name": "Premiere: Wolfszeit",
                  "description": null
                }
              }
            ]
          }
        }
      ]
    }
  ],
  "links": {
    "self": "http://beta.api.kulturdaten.berlin/v1/offer/",
    "first": "http://beta.api.kulturdaten.berlin/v1/offer/?page=1",
    "prev": null,
    "next": null,
    "last": "http://beta.api.kulturdaten.berlin/v1/offer/?page=1"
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

### **POST** `/v1/offer`

#### Request

```json
{
  "attributes": {
    "name": "New offer"
  },
  "relations": {
    "links": ["http://facebook.new-offer.com"]
  }
}
```

#### Response

```json
{
  "data": {
    "id": "ckr7icop10001ecp3cn900ujt",
    "type": "offer",
    "attributes": {
      "status": "draft",
      "recurrenceRule": null,
      "createdAt": "2021-07-17T10:28:13.000+02:00",
      "updatedAt": "2021-07-17T10:28:13.000+02:00"
    },
    "relations": {
      "translations": [
        {
          "id": 210,
          "type": "offertranslation",
          "attributes": {
            "language": "de",
            "name": "New offer",
            "description": null
          }
        }
      ],
      "dates": []
    }
  },
  "meta": {
    "language": "de"
  }
}
```
