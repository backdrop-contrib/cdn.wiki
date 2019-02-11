Welcome to the cdn wiki!

No cookies should be sent to the CDN
------------------------------------
Please note though that you should ensure no cookies are sent to the CDN: this
would slow down HTTP requests to the CDN (since the requests become larger:
they piggyback the cookie data).
You can achieve this in two ways:
  1) When you are using cookies that are bound to your www subdomain only
     (i.e. not an example.com, but on www.example.com), you can safely use
     another subdomain for your CDN.
  2) When you are using cookies on your main domain (example.com), you'll have
     to use a completely different domain for the CDN if you don't want
     cookies to be sent.
     So then you should use the CDN's URL (e.g. myaccount.cdn.com). But now
     you should be careful to avoid JavaScript issues: you may run into "same
     origin policy" problems. See admin/config/development/cdn/other for
     details.

If you just use the CDN's URL (e.g. myaccount.cdn.com), all cookie issues are
avoided automatically.