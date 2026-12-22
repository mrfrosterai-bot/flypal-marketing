# flypal-marketing — deploy copy of www.flypal.app

This repository only exists because the flypal.app domain is attached to the
Vercel project that deploys it. **Do not edit the site here.**

The source of the website is `website/` in
[SneaksNYC/flightsync-app](https://github.com/SneaksNYC/flightsync-app), next to
the app it describes, so the two keep the same design. To publish a change:

1. Edit and commit `website/` in flightsync-app.
2. Copy `website/index.html`, `website/fonts/`, `website/images/` and
   `website/logo.png` into this repository, commit, and push to `main`.
   Vercel publishes www.flypal.app within a minute.

`vercel.json` here is the deploy config for flypal.app: it sends share links that
land on flypal.app (`/?share=CODE`) to app.flypal.app with the code, and serves
`/privacy` and `/terms` from the app.

Once flypal.app is moved to the `flypal-website` Vercel project (which already
builds `website/` from flightsync-app), this repository can be archived.
