_Enabling feature flags for particular users unlocks trunk-based development, testing in production and beta releases. Your engineers can decouple deploy from release to increase their deployment frequency, while your QA team can verify correctness in the only environment that matters - production. Finally, product managers can gather feedback early by inviting invested users to beta programs._

You will have to define your user model and audience to get started:

```typescript
import { Keat } from "keat";

declare module "keat" {
  interface KeatNode {
    user: {
      id: string;
      email: string;
      earlyPreview: boolean;
    };
  }
}

const keat = Keat.create({
  audiences: {
    staff: (user) => user?.email.includes("@example.com") ?? false,
    beta: (user) => user?.earlyPreview ?? false,
  },
  features: {
    redesign: "staff",
    chatbot: ["staff", "beta"],
  },
});
```

Afterwards you start using your feature flags:

```typescript
const user = {
  id: "40581df8-1790-441c-85fd-81f41a3c9be8",
  email: "john.doe@example.com",
  earlyPreview: false,
};

keat.isEnabled("redesign", user); // true for your colleagues
keat.isEnabled("chatbot", user); // true for your colleagues and beta users
```

## Implementation details
The code block in which you define your user model is a TypeScript technique called declaration merging. Long story short, it tells TypeScript to override the User type. Once defined it will change from the default `string` to your definition to ensure at compile time that you made no mistakes.

Be sure to check [sticky audiences and user declaration merging](https://github.com/WitoDelnat/keat/wiki/Enable-flags-for-a-percentage-of-users#sticky-audiences-and-user-declaration-merging) when you want to enable flags for both particular and a percentage of users, as this might require some additional configuration.