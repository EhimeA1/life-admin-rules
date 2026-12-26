# Life Admin rules bundle

`bundle.json` is a signed, versioned list of the Canadian rules a personal
reminders app uses: dates and runways, each with its official source page
and the date it was last checked. It holds no personal data.

The app accepts a bundle only if its Ed25519 signature matches the public
key built into the app, its version is newer than the one in use, and every
rule the app needs is present. Anything else is ignored, and the app keeps
the last good bundle.

This is information only, never legal, tax or immigration advice. Always
check the official page.
