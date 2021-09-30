# `/v1/location`

A virtual location is actually an URL.

## Resource

| Features                             | Yes / No |
| ------------------------------------ | -------- |
| [Allows media](./Media.md)           | Yes      |
| [Allows links](./Link.md)            | Yes      |
| [Is taggable](./Tag.md)              | Yes      |
| [Is translatable](./Translations.md) | Yes      |

```ts
interface VirtualLocation = {
  id: string;
  type: "virtuallocation";
  attributes: {
    url: string;
  }
  relations: {
    translations?: [
      {
        id: number;
        type: "locationtranslation";
        attributes: {
          language: "de" | "en";
          name?: string;
          description?: string;
        };
      }
    ];
    address: Address;
    organizer?: Organizer;
    links?: Link[];
    media?: Media[];
    tags?: Tag[];
  };
}
```
