_Enabling feature flags for a percentage of users unlocks canary and A/B testing. Your engineers can release a feature to a small audience to gain confidence in stability and scalability, while your product managers can exploit it for data-driven discovery of unspoken preferences of users._

Keat's predefined audiences make it easy to get started:

```typescript
import { Keat } from "keat";

export const keat = Keat.create({
  features: {
    recommendations: "sticky-sm",
  },
});

const user = { id: "40581df8-1790-441c-85fd-81f41a3c9be8" };
keat.isEnabled("recommendations", user.id); // true for 10% of users
```

The following table lists all available audiences:

| Name      | Includes         |
| --------- | ---------------- |
| nobody    | 0% of requests   |
| everyone  | 100% of requests |
| dark-xs   | 3% of requests   |
| dark-sm   | 10% of requests  |
| dark-md   | 25% of requests  |
| dark-lg   | 50% of requests  |
| dark-xl   | 75% of requests  |
| sticky-xs | 3% of users      |
| sticky-sm | 10% of users     |
| sticky-md | 25% of users     |
| sticky-lg | 50% of users     |
| sticky-xl | 75% of users     |

The difference between dark and sticky is whether a user receives a consistent experience.

For example, rewriting a complex SQL query is an excellent candidate for dark audiences as it evaluates faster and doesn't require a reference to the user. A feature which is visible to a user on the other hand should in general always be sticky.

## Sticky audiences and user declaration merging

Sticky audiences are implemented by hashing a user's identifier and afterwards normalizing the result. The algorithm used to hash is [MurmurHash3](https://en.wikipedia.org/wiki/MurmurHash). The seed of this hashing algorithm is derived from the feature name to avoid that the same users always receive access first to new features.

It's important to configure the property that identifies your custom user.

For example, you would use ID tokens as follows:

```typescript
import { Keat } from "keat";

declare module "keat" {
  interface KeatNode {
    user: {
      sub: string;
      name: string;
      email: string;
      customClaim: string;
    };
  }
}

const keat = Keat.create({
  features: {
    recommendations: "sticky-xs",
  },
  userConfig: {
    idKey: "sub",
  },
});
```

This identifier defaults to `"id"`, in which case you can omit this configuration.