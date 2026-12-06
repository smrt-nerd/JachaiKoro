# JachaiKoro (যাচাই করো)

**Verify Before You Buy.**

JachaiKoro is a product verification and counterfeit monitoring platform for Bangladesh. Shoppers check packaging photos and QR or serial codes against manufacturer records and receive an explained result: Verified, Suspicious, or Inconclusive. Manufacturers register genuine products and receive hotspot alerts when shopper reports cluster in an area.

We start with cosmetics and skincare as our demo and first market, and are built for other packaged everyday products. The first version runs on the web, with a mobile app planned.

> Assessments are risk signals based on available evidence, not proof that a product is counterfeit.

## Competition

- **Event:** Aethermind 2026 National Innovation Challenge, hosted by BRAC University Computer Club (BUCC)
- **Theme:** AI and Software for Social Good with a Sustainable Business Model
- **Category:** FMCG & Retail (2.3), fake product detection
- **SDG alignment:**
    - SDG 3, Target 3.9: reduce illness and harm from hazardous chemicals by flagging potentially unsafe products for review.
    - SDG 12, Target 12.8: give people information to make informed choices before they buy.
- **Impact indicators (tracked monthly):** suspicious products flagged, reports escalated to manufacturers, products with documented manufacturer action.

## Team dum

All members are undergraduate students at BRAC University.

| Name | Role | GitHub |
|---|---|---|
| Md. Abdullah Rafid | Team Leader | [@smrt-nerd](https://github.com/smrt-nerd) |
| Kazi Fuad Been Eamin | Member | [@kazifuad9](https://github.com/kazifuad9) |
| Md. Sabit Morshedul Haque | Member | [@SabitMorshed](https://github.com/SabitMorshed) |
| Deepita Himadri | Member | [@dhimadri](https://github.com/dhimadri) |


## Links

- Pitch deck: https://drive.google.com/file/d/1cDC3D5Kvugbz87EGhH0p3RvgPSg5IMJc/view?usp=drive_link
- Frontend prototype (Figma): https://www.figma.com/proto/balNM5T7yZPCRCv3q63eui/JachaiKoro-Mockup-version-2?node-id=2003-2&p=f&t=hBEjAGVVfjk45GLq-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=2003%3A2&show-proto-sidebar=1
- Video pitch: https://youtu.be/1-y1jYgkcmY

## How it works

1. **Submit:** the shopper photographs the front label, back label, or batch code, or enters a QR code or barcode.
2. **Review:** the system compares the submission with manufacturer-registered references and returns Verified, Suspicious, or Inconclusive, with the reasons behind the result. A code match is the strongest signal; photo similarity is supporting evidence.
3. **Report:** the shopper can report where the product was found. Manufacturers review reports and investigate clusters.

## Planned architecture

- OCR reads batch and serial codes from label photos.
- Registered-product database lookup matches codes against manufacturer records.
- Image similarity compares packaging photos with manufacturer reference photos.
- Report clustering by area produces hotspot alerts for manufacturers.

Implementation begins in the build phase starting December 11, 2026.

## Business model

Free for shoppers, paid by businesses through three packages (Starter, Growth, Enterprise), scaling from product registration and consumer reports to analytics, hotspot alerts, and API integration.

## Roadmap

1. **Prototype:** photo and code checks, explained results, reporting, manufacturer tools.
2. **Validate:** test with shoppers, interview manufacturers and sellers, evaluate accuracy and usability.
3. **Partner and monetize:** onboard brands and importers, grow the product catalog, introduce paid monitoring.
4. **Expand:** launch a mobile app, add categories beyond cosmetics, add retailer integrations, explore consumer-protection partnerships.

## Repository status

This repository was created on or after November 25, 2026. Until the build phase begins on December 11, 2026 at 12:00 PM, it contains documentation only. All backend, database, and AI code will be written and committed during the December 11 to 20 build window, with each member committing from their own GitHub account.

## AI and third-party tools

- All images in the pitch deck and mockup that are generated fully by AI are labeled as such. Packaging illustrations and example data are fictional and for demonstration only.
- AI tools used for writing, design, or code assistance: [list tools, e.g. name and purpose]
- Third-party APIs and open-source libraries: [list; update during the build phase]

## License

Released under the MIT License. See [LICENSE](https://github.com/smrt-nerd/JachaiKoro/blob/main/LICENSE).
