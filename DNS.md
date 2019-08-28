DNS is the system that directs URLs like http://www.wehorr.org to the right place. Our DNS and domain name registration are handled through [Google Domains](https://domains.google.com), rather than AWS, as the only thing we have to pay for is the domain name registration and the user interface is somewhat more user-friendly.

We own one domain name, `wehorr.org` that we have to pay periodically to maintain.

# DNS

Under the DNS section of the Google Domains interface, there are a few settings that have to be set carefully.

1. Use the Google Domains nameservers.
2. DNSSEC should be enabled.
3. We don't need any registered hosts, or synthetic records.
4. Some custom resource records need to be created:
  * An A record, directing `@` at the IP address of the AWS instance of the website. Its TTL can be what you like, usually anything up to 24h. This is the default record that ensures that traffic to wehorr.org is directed at the website.
  * An A record, directing `web` at the IP address of the AWS instance of the website. Again, its TTL can be what you like. This directs traffic aimed at web.wehorr.org to our website. The primary purpose of this is to enable CloudFront to access the website.
  * A CNAME record, directing `www` at the domain name of our CloudFront instance (currently `d2ggh73mapl7cq.cloudfront.net`). This ensures that common traffic to www.wehorr.org hits CloudFront first, rather than hitting our website directly.

# Email

There is no dedicated mail server, but we rely on a series of Forwarding Emails. In practical terms, as many of these can be created as required. It's good practice to make sure that there is a webmaster@wehorr.org defined.