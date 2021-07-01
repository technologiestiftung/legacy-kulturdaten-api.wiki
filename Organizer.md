# `/v1/organizer`

This is the root entity of kulturdaten.berlin. All other entities (location, offer, as well as Users) belong to one or more organizers.

## Resource

```ts
interface Organizer {
  id: string;
  type: 'organizer';
  attributes: {
    status: 'draft' | 'published';
    createdAt: string;
    updatedAt: string;
    homepage?: string;
    email?: string;
    phone?: string;
  };
  relations: {
    translations?: [
      {
        id: number;
        type: 'organizertranslation';
        attributes: {
          language: 'de' | 'en';
          name?: string;
          description?: string;
        };
      }
    ];
    address?: {
      type: 'address';
      attributes: {
        street1: string;
        street2?: string;
        city: string;
        zipCode: string;
      };
    };
    types?: [
      {
        id: number;
        type: 'organizertype';
        attributes: {
          name: string;
        };
      }
    ];
    subjects?: [
      {
        id: number;
        type: 'organizersubject';
        attributes: {
          name: string;
        };
      }
    ];
    links?: [
      {
        id: number;
        type: 'link';
        attributes: {
          url: string;
        };
      }
    ];
  };
}
```
     