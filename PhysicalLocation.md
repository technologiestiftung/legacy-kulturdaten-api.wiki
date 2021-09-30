# `/v1/location`

A physical location describes a room you can actually navigate to in the real world with all information needed to do so.

## Resource

| Features                             | Yes / No |
| ------------------------------------ | -------- |
| [Allows media](./Media.md)           | Yes      |
| [Allows links](./Link.md)            | Yes      |
| [Is taggable](./Tag.md)              | Yes      |
| [Is translatable](./Translations.md) | Yes      |

```ts
interface PhysicalLocation = {
  id: string;
  type: "physicallocation";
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
