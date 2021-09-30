Addresses describe an actual place in the real world.

## Resource

```ts
interface Address {
  type: "address";
  attributes: {
    street1: string;
    street2?: string;
    city: string;
    zipCode: string;
  };
}
```
