# Cookie Banner (unmaintained 2021 prototype)

> [!WARNING]
> This is an old prototype, not a PostHog product. The code in `src/cookiebanner.js` has not changed since December 2021. PostHog does not maintain it, support it, or plan to release it. Do not use it in production. Do not expect a GA version.

This repository stays public for reference only. See the supported options below.

## Use cookieless mode in posthog-js

PostHog can run without cookies. Set `cookieless_mode` when you initialize posthog-js. The `on_reject` value uses cookieless tracking until the user accepts cookies:

```javascript
posthog.init('<ph_project_api_key>', {
    api_host: '<ph_client_api_host>',
    cookieless_mode: 'on_reject',
})
```

Read the [cookieless tracking tutorial](https://posthog.com/tutorials/cookieless-tracking) for the full setup.

## Build a cookie banner in your framework

To show a consent banner and gate PostHog behind it, follow the tutorial for your framework:

* [React](https://posthog.com/tutorials/react-cookie-banner)
* [Next.js](https://posthog.com/tutorials/nextjs-cookie-banner)
* [Vue](https://posthog.com/tutorials/vue-cookie-banner)

## Why this repository still exists

The prototype had serious problems that PostHog never fixed:

* It removes every cookie when a user rejects one cookie category, because it cannot tell which cookie belongs to which category.
* It can remove essential cookies.
* It cannot remove HTTPOnly cookies.
* It was not tested on mobile.

These problems make the prototype unsafe for GDPR consent. Use the supported options above instead.
