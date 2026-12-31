# QueryCast website

The marketing site for [QueryCast](https://github.com/QueryCast/querycast), served at https://querycast.app. Built with
[Astro](https://astro.build) as a static site.

```sh
bun install
bun run dev      # http://localhost:4321
bun run build    # writes dist/
```

Vercel detects Astro. Visits are counted with PostHog, without cookies, only when the build has `PUBLIC_POSTHOG_KEY` and
`PUBLIC_POSTHOG_HOST` (`https://us.i.posthog.com` or `https://eu.i.posthog.com`). Set them for Production only.

The site is licensed under Apache 2.0. The QueryCast name and logo are covered by the [trademark policy](https://github.com/QueryCast/querycast/blob/main/TRADEMARK.md) instead.
