# Tech fact: DNS caching is why a site change can take a while to show up

When you visit a website, your computer, your router, and your ISP each cache the DNS answer for a while — the duration is set by the record's TTL (time to live).

So after a DNS change, some people see the new site instantly and others keep landing on the old one until their cached answer expires. That is also why `flushdns`-style tricks only clear your own machine's cache, not the ones upstream.

— 2026-12-16
