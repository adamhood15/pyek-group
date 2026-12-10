# Promotion Schema Markup (Yahoo / Schema.org) in Emails

Notes and implementation plan for future agents. Source: https://senders.yahooinc.com/promotions-and-schema/ (read 2026-12-08). Schema reference: https://schema.org/Coupon. Questions to Yahoo: mail-questions@yahooinc.com.

## What it is

Yahoo calls it "Email Structured Data and Schema." A sender embeds Schema.org data in the email, and Yahoo Mail can read the campaign details (description, expiry, image, promo code) and render them as a card. Per the page:

- Cards can appear inside the active campaign email and inside other emails from the same brand (for example an order confirmation).
- Increased reach on Yahoo Sports and Yahoo Shopping.
- The page also mentions "priority placement" for package tracking and travel itineraries. Not relevant to our promotions and no markup is given.
- Formats allowed: Microdata or JSON-LD. Only a JSON-LD example is given. **We use JSON-LD.**

The Yahoo page lists no registration or eligibility rules. None are needed; do not invent any.

## When to use it

Add schema only for emails with a real, time-bound promotion: a sale, discount, promo code, BOGO, free upgrade, or similar offer with a landing page and an end date. Do not add it to announcements, event reminders, closures, or emails with no offer. If unsure, ask the user.

## Markup

JSON-LD in a script tag in the `<head>`, after `<title>`. Template:

```html
<script type="application/ld+json">
{
  "@context": { "@vocab": "http://schema.org/" },
  "@graph": [
    {
      "@type": "Coupon",
      "description": "Short description of the offer",
      "promoCode": "CODE",
      "url": "https://typhoontexas.com/houston/buy-tickets/?promo=CODE&utm_source=mailchimp&utm_medium=email&utm_campaign=TTH-26-000-Name-Dec26",
      "validFrom": "2026-12-01T00:00:00",
      "validThrough": "2026-12-31T23:59:59",
      "image": { "@type": "ImageObject", "url": "https://typhoon-texas.s3.us-east-1.amazonaws.com/houston/2026/JOB-CODE/1-hero.png" },
      "seller": { "@type": "Organization", "name": "Typhoon Texas Houston" }
    }
  ]
}
</script>
```

Fields (Yahoo's table):

| Field | Required | Notes |
|-------|----------|-------|
| description | Yes | Briefly describes the offer |
| url | Yes | Landing page for the card's action |
| validThrough | Yes | ISO 8601 date or date-time. End of the offer |
| seller.name | Yes | Organization offering the deal |
| validFrom | No | ISO 8601 start |
| image.url | No | Image related to the offer |
| broker.name | No | Only if the distributor differs from the seller |
| promoCode | No | Promo code tied to the offer |

Use one Coupon object per distinct offer (the Yahoo example has two inside `@graph`).

## Conventions for our emails

- Seller name is the brand's sender name: Cowabunga Vegas, Typhoon Texas Austin, Typhoon Texas Houston, Daytona Lagoon.
- `url` follows the email's button link, including the UTM rules in CLAUDE.md (same `utm_campaign` value as every other link).
- Dates must match the offer dates in the Wrike ticket and the email copy. Use the brand's local time, no timezone suffix (the Yahoo page does not specify timezone handling). `validThrough` is the last moment the offer is valid.
- `description` and any copy-derived text follow the copy rules in CLAUDE.md (capitalize "Summer" and "Season Pass").
- `image.url` must be an S3 image already used in the email, and must return 200. Use `https://`. (Yahoo's own example uses `http://`, which we should not copy.)
- Keep the JSON valid. Double quotes only, no trailing commas, no comments.
- Put the script in the `<head>`, and keep all merge tags and the DPI block as they are. No other HTML change is needed. The markup is invisible in the body, so Email on Acid screenshots should not change.

## Decisions

- Always use `https://` for every URL in the markup (Yahoo's own example uses `http://`; do not copy that).
- No registration or whitelisting is needed. This is just code added to the email `<head>` for promotion emails. Do not ask Yahoo or the user about registration.
- Follow the Yahoo code example's field spelling (`image.url`, `seller.name`, `broker.name`, `promoCode`), which is valid Schema.org.
- Validate by parsing the JSON locally (see plan). Optionally also use https://validator.schema.org/.
- On the first draft that uses schema, check that Mailchimp kept the `<script>` after upload, and tell the user.

## Implementation plan for an agent

1. Confirm the email has a time-bound promotion (see "When to use it"). If not, skip.
2. From the Wrike ticket, collect: offer description, start and end dates, promo code (if any), landing page URL, image.
3. Add the JSON-LD block to the email's `index.html` `<head>` after `<title>`, using the template above.
4. Validate locally before testing:
   ```
   python3 -I -c "import re,json,sys;h=open(sys.argv[1]).read();[json.loads(m) for m in re.findall(r'<script type=\"application/ld\+json\">(.*?)</script>',h,re.S)];print('JSON-LD OK')" path/to/index.html
   ```
   Also check that `validThrough` is after `validFrom`, and that `url` and `image.url` return 200.
5. Run the normal Email on Acid cadence (the markup should cause no visual change) and the usual Mailchimp draft deploy.
6. After the first Mailchimp draft with schema, check that the script survived upload and tell the user the result.
7. In the summary to the user, state that schema was added and list the offer dates used, so they can verify them.

## Rollout notes

- Start with one email as a pilot and report what Mailchimp does with the script before using it on every promo.
