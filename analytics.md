## `@astroutils/analytics` documentation

which analytics provider are you using?

* [umami](#umami)

don't see your provider? [submit a request for us to add one](https://github.com/gurkz-oss/astroutils/issues/new)

### umami

**step 1: install the package**
```sh
pnpm add @astroutils/analytics
```

**step 2: import it into your layout**

```astro
---
// src/layouts/Layout.astro (or wherever your layout is)
import { Analytics } from "@astroutils/analytics/umami";
---

...
<Analytics host="the url to the script" websiteId="your website id" />
```

**you're done! congrats! 🎉**
