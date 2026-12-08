# What do HubSpot's free and Starter plans give us for forms, follow-up and UK consent on a static site?

Research for [#5](https://github.com/waynetheisinger/post-quantum-cryptography/issues/5) (map [#3](https://github.com/waynetheisinger/post-quantum-cryptography/issues/3)). Compiled 8 December 2026 from HubSpot's pricing pages, product catalog, knowledge base and developer docs, and the ICO's PECR guidance.

**Confidence markers.** Unmarked claims come from the HubSpot or ICO page linked inline. *(inferred)* means a conclusion drawn from those pages, not stated by them. *(test)* means something to check in the portal before relying on it. *(USD only)* means HubSpot publishes the figure only in dollars.

## The short answer

- **Cheapest plan that does v1: Marketing Hub Starter, one seat.** It costs **£7 per seat per month** under HubSpot's current new-customer discount. In dollars the discount is $7 paid annually upfront or $10 month-to-month; the GBP monthly figure isn't shown. The list price is **£18 per seat per month**. There is **no onboarding fee**, and Starter includes **1,000 marketing contacts**. One seat costs about £84 a year at the discount, or £216 at list price *(inferred, ex VAT)*.
- **Free can technically do v1, but not on brand.** Free can capture leads, send one automatic email per form, and send scheduled one-off emails to a segment. Its emails and forms carry HubSpot branding, it allows 2,000 sends a month, and it has only 10 custom properties. Starter removes the branding and raises the limits.
- **No plan below Professional gives true drip automation.** Delayed multi-step workflows and sequences need Marketing Hub Professional (from £702 a month plus a **£2,600** onboarding fee) or Sales Hub Professional. v1 doesn't need them. The report email is a form automation, and the January follow-ups are ordinary marketing emails scheduled to a segment.
- **Consent approach:** turn on HubSpot's data privacy settings. On the form, use notice and consent with **one unticked checkbox for a "Post-quantum updates" subscription type**. Under PECR, emailing UK corporate subscribers needs no consent, but sole traders and some partnerships do, and one checkbox covers both. Leave **double opt-in off** in v1. On Free and Starter it is account-wide, so it would also apply to Digital Orchid's forms in the shared portal, and it would hold back the report email until the person confirms.
- **Claude access:** HubSpot has an official **HubSpot connector for Claude** (MCP), free on every HubSpot tier. It can read and write contacts, properties, segments, marketing emails and pipelines, but it can't delete anything and doesn't cover forms or workflows. For code such as the checker posting results, use the **Forms submission API**. New private apps can no longer be created in this account (since 26 October 2026), so token-based API access now uses **Service Keys**.

## How v1 maps onto HubSpot

| v1 step | HubSpot feature | Free | Marketing Hub Starter |
|---|---|---|---|
| Capture on the static Netlify site | HubSpot form embed code, or a POST to the Forms submission API from the checker | Yes, with HubSpot branding on the form | Yes |
| Store checker results (domain, verdict, TLS details) | Custom contact properties, filled by hidden fields or API fields | **10 custom properties in total** | 1,000 per object |
| Immediate report email | Form automation ("send email after form submission"), which sends a marketing email with personalisation tokens | 1 automated email per form, 1 action | 1 simple workflow per form, up to 10 actions (email plus list, internal notification, webhook and so on) |
| Scheduled follow-up from 4 January | A regular marketing email scheduled for a date and time, sent to an active segment | Yes, but 2,000 sends a month with HubSpot branding; 10 active segments | 5 times the contact tier each month (5,000 at 1,000 contacts), no HubSpot branding; 50 active segments |
| Timed drip (day 3, day 10...) | Workflows | No | No (Professional only) |
| Handover to Digital Orchid | Lifecycle stages plus a deal pipeline | 1 HubSpot-provided pipeline per object | 15 pipelines |

## Findings by question

### Embedding sign-up forms on a static site

- HubSpot forms can be used on any external site on "All products and plans". Copy the embed code from **Actions > Share** and paste it into the page HTML. Changes made in the forms tool update the live form. ([Use HubSpot forms on an external site](https://knowledge.hubspot.com/forms/how-can-i-share-a-hubspot-form-if-im-using-an-external-site))
- Analytics need the HubSpot tracking code on the page. Add the domain as a site domain, otherwise "submissions to the form will also be filtered to your spam submissions". (same article)
- Raw HTML styling for embedded forms needs a Marketing Hub subscription, which Starter counts as. Free forms show HubSpot branding. (same article; [free tools catalog](https://legal.hubspot.com/hubspot-product-and-services-catalog/free-tools))
- **The checker can skip the embed and POST directly:** `POST https://api.hsforms.com/submissions/v3/integration/submit/{portalId}/{formGuid}`. The call is unauthenticated and "supports cross-origin (CORS) AJAX requests". It takes up to 1,000 `fields` (each with `objectTypeId`, `name` and `value`), a `context` with `hutk` (the tracking cookie) and `pageUri`, and `legalConsentOptions`. Fields are validated against the form, so every field must exist on the form, as a hidden field if necessary. Watch for the `FIELD_NOT_IN_FORM_DEFINITION` error. ([Submit data to a form, unauthenticated](https://developers.hubspot.com/docs/api-reference/legacy/marketing/forms/v3-legacy/submit-data-unauthenticated.md))
- Account limits: 10,000 forms, 1,000 fields per form, 1,000 submissions per contact. ([Technical limits](https://legal.hubspot.com/hubspot-product-and-services-catalog/technical-limits))

### Automated follow-up: form automation, workflows, sequences

- **Form automation (simple workflows).** On Free there is one "Send an email after form submission" workflow per form, with "a limit of one action for each simple workflow". On Marketing Hub Starter, "you can add up to 10 actions in a simple workflow and create one simple workflow for each form". The actions are a marketing email, internal email notification, internal marketing email, create a record or task, assign the contact, add to or remove from an ads audience or static list, and send a webhook. The article lists no delay action. ([Form automations](https://knowledge.hubspot.com/forms/form-automations))
- **Workflows** (multi-step, delays, branching) need Marketing Hub Professional, with "Up to 300 workflows". Automated emails for workflows likewise need Professional or Enterprise. ([Marketing Hub pricing, GBP](https://www.hubspot.com/pricing/marketing?currencyCode=GBP); [Create and send marketing emails](https://knowledge.hubspot.com/marketing-email/create-and-send-marketing-emails))
- **Sequences** need **Sales Hub or Service Hub Professional or Enterprise** and an assigned Sales or Service seat. They are "one-to-one sales emails" sent through the user's connected inbox. Automatic enrolment from a form also needs workflows. Sequences are not the tool for subscriber follow-up. ([Create and edit sequences](https://knowledge.hubspot.com/sequences/create-and-edit-sequences))
- **Scheduled broadcasts** are available on every plan: "send right away or schedule a regular email for a later date and time", to chosen segments, with exclusions, in the account's, your own or each recipient's time zone. The from address must be on a connected domain or be verified. ([Create and send marketing emails](https://knowledge.hubspot.com/marketing-email/create-and-send-marketing-emails))
- *(inferred)* So v1 follow-up means writing each January email in advance and scheduling it to an active segment such as "subscribed to Post-quantum updates, not yet handed over". Each new subscriber gets the next scheduled send, not a personal day-N drip. Professional only becomes worth it if per-subscriber timing proves to matter.

### Marketing email limits and branding

| | Free | Starter | Professional |
|---|---|---|---|
| Monthly sends | 2,000 per calendar month | 5 × marketing contact tier (5,000 at 1,000 contacts) | 10 × contact tier |
| HubSpot branding | Yes | Removed | Removed |
| Automated actions | 1 | Up to 10 | Unlimited |

Sources: [Marketing Hub pricing, GBP](https://www.hubspot.com/pricing/marketing?currencyCode=GBP) and [free tools catalog](https://legal.hubspot.com/hubspot-product-and-services-catalog/free-tools). The [product catalog](https://legal.hubspot.com/hubspot-product-and-services-catalog) states the Starter limit as "5 times per contact per calendar month", with no separate sending fees. The US-price Starter page notes that Starter requires connecting a sending domain ([Marketing Hub Starter](https://www.hubspot.com/pricing/marketing/starter)). *(inferred)* Set up SPF, DKIM and DMARC for the sending domain before 18 December.

With a paid Marketing Hub subscription, "only marketing contacts can receive these emails" ([Create and send marketing emails](https://knowledge.hubspot.com/marketing-email/create-and-send-marketing-emails)). Contacts created by the lead-magnet form must be set as marketing contacts *(test: check the form's "set as marketing contact" option)*.

### Custom properties, lifecycle stages and pipelines

- **Custom properties:** Free allows "10 total custom properties". Starter (Smart CRM Starter) allows "1K per object". ([free tools catalog](https://legal.hubspot.com/hubspot-product-and-services-catalog/free-tools); [products catalog](https://legal.hubspot.com/hubspot-product-and-services-catalog/products)) *(inferred)* The checker needs about 4 to 6 properties (checked domain, verdict, TLS version, key-exchange group, what's holding it back, check date). On Free those would use most of the 10, and Digital Orchid's CRM needs would have to share what is left.
- **Segments (lists):** Free allows 10 active and 1,000 static segments, with criteria limited to form submissions, contact properties and email activity. Starter allows 50 active and 1,000 static. (same catalog pages)
- **Pipelines:** Free gets "1 HubSpot-provided pipeline per object type". Starter gets "15 total pipelines" across object types. (same catalog pages; [CRM pricing, GBP](https://www.hubspot.com/pricing/crm?currencyCode=GBP))
- **Lifecycle stages:** the standard contact property exists on every plan. None of the pages fetched for this research gives per-plan limits for editing the stages *(test: check whether Starter allows renaming or adding stages; v1 can use the defaults: Subscriber → Lead → Marketing qualified lead (on "asked for help") → Opportunity)*.

### UK GDPR and PECR consent

**HubSpot's tools (all available on "All products and plans"):**

- **Data privacy settings:** turn them on in Settings > Privacy & Consent > Data privacy settings. New forms then get a data privacy section, and the cookie banner switches on. HubSpot recommends also switching on **Limit emails to contacts with a subscription**. Permanent delete is available whatever the setting. ([Turn on data privacy settings](https://knowledge.hubspot.com/privacy-and-consent/how-do-i-turn-on-gdpr-functionality-in-my-hubspot-account))
- **Form notice and consent options:** HubSpot offers three. ([Add notice and consent to a form](https://knowledge.hubspot.com/forms/add-notice-and-consent-information-to-your-hubspot-form))
  1. *Implicit processing consent with individual checkboxes for communications.* Submitting gives consent to processing, and each checkbox subscribes the person to a named subscription type. If the box is left unticked, the submission is still processed but the person is not subscribed.
  2. *Separate consents.* There is also a required "consent to process" checkbox.
  3. *Legitimate interest.* No consent is asked for. The visitor sees a notice and can unsubscribe at any time.
  The legal basis is recorded as "Freely given consent from contact" for the consent options. Legitimate interest is recorded as `LEAD` or `CUSTOMER` (see the Forms API `legitimateInterest.legalBasis` field). Consent checkboxes can't be pre-ticked.
- **Lawful basis tracking:** a "Legal basis for processing contact's data" property, with options for consent, contract and three kinds of legitimate interest. ([Track legal basis of processing](https://knowledge.hubspot.com/contacts/how-can-i-track-lawful-basis-of-processing-in-hubspot)) HubSpot's own playbook warns against relying on legitimate interest "simply because you think it is easier". ([HubSpot GDPR product playbook](https://www.hubspot.com/data-privacy/gdpr/hubspot-product-playbook))
- **Through the API:** `legalConsentOptions.consent` takes `consentToProcess`, `text` and `communications[{value, subscriptionTypeId, text}]`. `legalConsentOptions.legitimateInterest` takes `value: true`, `subscriptionTypeId`, `legalBasis` and `text`. ([Forms submission API](https://developers.hubspot.com/docs/api-reference/legacy/marketing/forms/v3-legacy/submit-data-unauthenticated.md))
- **Double opt-in:** the basic version on Free and Starter "applies to all forms and pages". It uses a default confirmation email; only the sender, language and subject can change. It covers HubSpot forms, non-HubSpot forms, lead ads and the Forms API. Until a contact confirms, "you will not be able to email these contacts". The advanced version (selected forms only, custom email, confirmation page) needs Professional. ([Set up double opt-in](https://knowledge.hubspot.com/marketing-email/set-up-double-opt-in-for-emails))

**What UK law asks (ICO, PECR):**

- "You can email or text any corporate body": companies, Scottish partnerships, LLPs and government bodies. Good practice is to keep a do-not-email list. Sole traders and some partnerships count as individuals and need specific consent, or the soft opt-in. The soft opt-in doesn't cover new prospects. Every email must say who it is from and give a working way to opt out. ([ICO: Electronic mail marketing](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guide-to-pecr/electronic-and-telephone-marketing/electronic-mail-marketing/))
- The ICO notes that this guidance "is under review and may be subject to change" because of the Data (Use and Access) Act 2025. Re-check it before launch.
- UK GDPR still applies to named people at corporate addresses (same page), so the privacy notice and lawful basis are needed either way.

**Recommendation** *(inferred)*:

1. Turn on data privacy settings. Create a subscription type, **"Post-quantum updates"**, separate from Digital Orchid's own types in the shared portal.
2. Use option 1 on the form: processing on submit, plus one unticked checkbox along the lines of "Send me occasional emails about keeping my site post-quantum ready". This covers sole traders as well as companies, and gives a clean consent record, which is safer than legitimate interest for a list that includes individuals.
3. **Show the report on screen** as well as emailing it. The report is what the person asked for, so it shouldn't depend on the marketing checkbox. *(test: whether the form-automation report email still sends to someone who left the box unticked once "Limit emails to contacts with a subscription" is on; if not, the on-screen report covers them)*
4. Leave double opt-in **off** for v1. UK law doesn't require it *(inferred: the ICO guide above sets no such rule)*. HubSpot's basic double opt-in can't be scoped to one form, so it would also catch Digital Orchid's forms. It would also block the report email until the person confirms.

### API, tokens and Claude

- **The HubSpot connector for Claude** is HubSpot's official MCP connector. It is available on all HubSpot plans and needs a paid Claude plan. It connects through OAuth from Claude's connector settings. Its access follows the user's HubSpot permissions. It can read, create and update contacts, companies, deals, leads, segments, marketing emails, landing pages, campaigns, pipelines and engagements, and can read and create properties. It **cannot delete**, it works on **10 records at a time** in bulk, it logs every write to the audit log, and it lists **no forms or workflows**. HubSpot recommends setting write tools to "Needs Approval". The help article doesn't mention Claude Code or a raw MCP URL. ([Set up the HubSpot connector for Claude](https://knowledge.hubspot.com/integrations/set-up-and-use-the-hubspot-connector-for-claude); [hubspot.com/claude/connector](https://www.hubspot.com/claude/connector))
- **Private apps are closed to new accounts.** HubSpot stopped new legacy private apps on 28 September 2026 for accounts created that day or later, and on 26 October 2026 for older accounts. Existing ones keep working. The replacement is **Service Keys** (Settings > Integrations > Service Keys, or Development > Keys > Service keys), with scoped permissions, activity logging and a 7-day rotation grace period. Service Keys "do not support webhooks". ([Changelog, 27 Aug 2026](https://developers.hubspot.com/changelog/legacy-private-app-creation-sunset); [Account service keys](https://developers.hubspot.com/docs/apps/developer-platform/build-apps/authentication/account-service-keys)) No tier requirement is stated.
- **API limits on Free and Starter:** 100 requests per 10 seconds and 250,000 a day. Capacity packs raise both. ([Technical limits](https://legal.hubspot.com/hubspot-product-and-services-catalog/technical-limits))
- *(inferred)* For v1 the checker needs no secret at all, because the Forms submission endpoint is unauthenticated. Keep any Service Key for back-office scripts, kept in 1Password, never in the static site.

## Pricing (GBP, as displayed 8 December 2026)

| Plan | Price | Seats | Onboarding | Marketing contacts |
|---|---|---|---|---|
| Free | £0 | Up to 2 users | None | not stated (2,000 sends/month cap) |
| **Marketing Hub Starter** | **£7/seat/month** (new-customer offer); list **£18/seat/month** | 1 Core Seat included | None ("you won't need to buy onboarding") | 1,000 included |
| Marketing Hub Professional | £702/month (probably annual) or £780 (probably monthly) | 3 Core Seats; extra seats from £40/month | **£2,600 one-off, required** | 2,000 included |

Sources: [Marketing Hub pricing, GBP](https://www.hubspot.com/pricing/marketing?currencyCode=GBP) and [CRM pricing, GBP](https://www.hubspot.com/pricing/crm?currencyCode=GBP).

- **Annual vs monthly:** the GBP card offers "Pay Monthly" and "Pay Annually (Best Value)", but doesn't label which price is which. The FAQ (USD only) says: "Starter is normally priced at $20/month per seat, but new customers can get a limited-time discount: $7/month per seat with an upfront annual payment, or $10/month per seat month-to-month with no annual commitment." The page doesn't say how long the discount lasts or what renewal costs. *(test: confirm the £ monthly figure and the renewal price at checkout)*
- **Extra marketing contacts** *(USD only)*: $50 per 1,000 for 1,001 to 3,000, $45 for 3,001 to 5,000, and $40 above 5,000. Contacts not marked as marketing contacts are free, up to 15 million. You can't drop to a lower contact tier until renewal. ([products catalog](https://legal.hubspot.com/hubspot-product-and-services-catalog/products); [Marketing Hub pricing](https://www.hubspot.com/pricing/marketing?currencyCode=GBP))
- Starter includes 500 HubSpot Credits a month for AI actions. ([catalog](https://legal.hubspot.com/hubspot-product-and-services-catalog))
- *(inferred)* Prices are shown ex VAT.

## Open items to test in the portal

1. Whether a form-automation report email reaches a contact who left the updates box unticked, once "Limit emails to contacts with a subscription" is on.
2. The form option that sets new contacts as marketing contacts, so they count toward the 1,000.
3. That hidden fields for checker results are accepted by the Forms submission API and show up as personalisation tokens in the report email.
4. The GBP month-to-month Starter price and the renewal price at checkout.
5. Whether lifecycle stages can be edited on Starter.
