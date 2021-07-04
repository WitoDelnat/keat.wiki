**Toggling a feature** allows us to enable or disable it. It's the bread and butter of feature management tools and in Keat it comes down to increasing or decreasing the reach of your audience.

Generally you'll make a trade-off between propagation speed and operational simplicity.

## Using environment variables

_Environment variables favour operational simplicity over propagation speed._

You can use the `fromEnv` utility to implement this as follows:

```typescript
import { Keat, fromEnv } from "keat";

export const keat = Keat.create({
  features: {
    redesign: fromEnv(process.env.ENABLE_NEW_UI_TO, "everyone"),
    recommendations: fromEnv(process.env.ENABLE_RECOMMENDATIONS_TO, "sticky-sm"),
  },
});
```

Afterwards you can start toggling your feature flags:

```bash
ENABLE_RECOMMENDATIONS_TO=sticky-md
```

The _redesign_ will fallback to `everyone`, while _recommendations_ reach has been increased to a medium sticky audience.

To use multiple audiences, simply use a comma separated string:

```bash
ENABLE_RECOMMENDATIONS_TO=staff,beta,sticky-md
```

## Using remote configuration

_Remote configuration favours propagation speed over operational simplicity._

You can integrate with your remote configuration tool like this:

```typescript
import { Keat } from "keat";

export const keat = Keat.create({
  features: {
    redesign: "everyone",
    recommendations: "sticky-sm",
  },
  remoteConfig: {
    kind: "poll",
    fetch: async () => {
      const response = await fetch("http://localhost:8080/config");
      if (!response.ok) throw new Error("request failed");
      return await response.json();
    },
  },
});
```

This technique can be used with Firebase Remote Config, an AWS S3 bucket or as seen in the example, simply an endpoint on your backend server. By default, Keat will fetch the remote configuration every minute and merge it afterwards.

The expected response is a record which maps feature names to their updated audience.

To illustrate, this is the server response when you want to increase the reach of _recommendations_:

```json
{
  "recommendations": "sticky-md"
}
```

To use multiple audiences, simply use a JSON array of strings:

```json
{
  "recommendations": ["staff", "beta", "sticky-md"]
}
```
