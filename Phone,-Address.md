# Phone

By default, the Phone *isn't included.* It's not queried for, it's not in any component, it doesn't exist except for its tests. This is because there's no good way to hide your phone number from people who are inclined to dig around in their browser's DevTools / React Dev Tools.

<blockquote class="twitter-tweet" data-lang="en" data-theme="light"><p lang="en" dir="ltr">OR, and this is really 300 IQ, just *don&#39;t query for sensitive data.* Never enters the app, never becomes a problem. more giga brain problem solving at 8pm</p>&mdash; kayak 👩‍💻 (@mynameis_kayak) <a href="https://twitter.com/mynameis_kayak/status/1355446092981096451?ref_src=twsrc%5Etfw">January 30, 2021</a></blockquote>

It's 100% functional, just not included by default. I need it for my own purposes, but it's not something I necessarily want to advertise to randos on the internet.

---

# Address

By default, Address only queries for `city`, `region`, and `countryCode` fields, and so only renders an excerpt like this:

> San Francisco, California, US

The rest of the spec is properly handled, but you'll need to add queries for the remaining fields, and override `<Address />`'s `restrictDisplay` prop.