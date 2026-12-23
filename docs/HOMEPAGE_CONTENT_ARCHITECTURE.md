# Royal Connect Africa — Homepage Content & Architecture

**Status:** Implementation draft — review required  
**Source:** `main` at `87de98a3750a347569a033762406ccf65eea2082`  
**Scope:** Reorganise the existing homepage; preserve the current brand system and existing integrations.  
**Deployment:** Not authorised by this change.

## Positioning

**Hero headline:** The bridge between East African heritage and Gulf opportunity.  
**Supporting copy:** Royal Connect Africa connects people and organisations across Uganda and the UAE through considered travel planning, practical market guidance and carefully scoped cross-border enquiries.  
**Primary CTA:** Start an Enquiry → `#contact`  
**Secondary CTA:** Explore Services → `#services`

Avoid implying a licensed travel operator, customs agent, government representative, established supplier network or active transaction platform unless documentary evidence is added.

## Sitemap / homepage order

1. Hero — Uganda ↔ UAE positioning and primary enquiry CTA.
2. Services — three entry points: Tourism, Digital Services, Exports.
3. About RCA — purpose and corridor context.
4. Tourism details — Tooro heritage tour, custom itinerary planning, airport transfer/local guide support; each labelled enquiry-only and subject to confirmation.
5. How We Work — brief → scope check → written confirmation → proceed only after agreement.
6. Exports — sourcing research, supplier discovery/verification enquiries and trade intelligence; no guaranteed suppliers or transactions.
7. Digital Services — civic-access information/research concept only; no government processing, representation, application intake or payment handling.
8. Contact — WhatsApp, email, existing forms and verified social links.
9. Footer — core navigation and contact.

## Service block copy

### Tourism
**Explore Uganda with local context.**  
Start with a considered conversation about your route, timing and interests. RCA can discuss a Tooro heritage journey, a tailored Uganda itinerary or airport-transfer and local-guide support. Availability, inclusions, provider arrangements and pricing must be confirmed in writing before any booking or payment.

CTA: **Discuss a Uganda Journey** → `#journeys`  
Availability label: **Enquiry only — confirmation required.**

### Digital Services
**Clear information for cross-border decisions.**  
Explore practical digital guidance and research resources that help people understand where to find relevant information and official channels. RCA's Civic Access material is an informational research concept, not a government service or application-processing channel.

CTA: **Explore Civic Access** → `/civic-access/`  
Availability label: **Information and research only — no applications or government transactions.**

### Exports
**Research the opportunity before making the introduction.**  
RCA can receive enquiries about Uganda–UAE sourcing, product research, supplier discovery and trade information. Every request is reviewed for fit and scope. Supplier identity, product quality, compliance, logistics, availability and commercial terms require independent verification before a transaction.

CTA: **Discuss a Trade Enquiry** → `#trade`  
Availability label: **Scoped by enquiry — no supplier or transaction guarantee.**

## About copy

Royal Connect Africa is building practical connections between Uganda and the UAE. We bring cross-corridor context to travel, sourcing and information enquiries, with an emphasis on clarity, careful scoping and direct communication. We confirm what can be supported before anyone makes a commitment.

## How we work

1. **Tell us what you need.** Share the destination, product, question, timing and intended outcome.
2. **We review the brief.** We assess whether the request fits our current scope and what evidence or third-party confirmation is needed.
3. **You receive a clear next step.** We explain what is possible, what remains unverified, expected responsibilities and any applicable third-party costs.
4. **Proceed only after confirmation.** No booking, sourcing commitment or paid work is implied by submitting an enquiry.

## Proof and trust policy

- Do not invent testimonials, customer counts, partner relationships, certifications, supplier networks or government affiliations.
- No testimonial or partner logo section is to be published until permission and evidence are recorded.
- Until then, use process transparency and explicit service-status labels instead of social-proof placeholders.
- Retain current contact routes only after verifying that each is controlled and monitored by RCA.

## Brand system to preserve

- Colours: Earth `#1A0F06`, Bark `#2D1A0A`, Clay `#8B4513`, Terracotta `#C1622A`, Sand `#D4A853`, Gold `#E8C870`, Sage `#4A7C59`, Cream `#F5EDE0`, Warm `#FAF6F0`.
- Headings: Cormorant Garamond.
- Body/UI: Outfit.
- Existing logo: `assets/brand/rca-logo.png`.
- Existing favicon: `assets/brand/favicon.jpg`.

## Contact and social destinations found in current source

- WhatsApp: https://wa.me/971544392894
- Email: kayzjoel@gmail.com
- Instagram: https://www.instagram.com/royal_connectafrica
- LinkedIn: https://www.linkedin.com/in/kaizire-joel (personal profile; do not label as an RCA company page).

## Implementation and release checks

- Preserve existing form IDs, field names, Formspree endpoint and success/error handling.
- Do not submit live forms during validation.
- Check mobile and desktop navigation, anchors, external links, keyboard focus and contrast.
- Confirm the Civic Access route exists and remains clearly labelled as research/information.
- Verify public preview and production separately.
- No deployment or production promotion in this branch.
