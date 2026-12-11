# Legal Compliance for Subscription Checkout Design in DACH Markets

## What does the German Buttonloesung (Section 312j BGB) require for subscription checkouts?

### Takeaway
Section 312j BGB requires that the final order button in an online checkout clearly communicates that the customer is entering a payment obligation, using wording such as "zahlungspflichtig bestellen" (order with obligation to pay), and that essential contract information -- including total price, taxes, and minimum subscription term -- is displayed immediately before the button without requiring scrolling.

### Cited Findings
- The standard compliant button label is "zahlungspflichtig bestellen" (order with obligation to pay) or an equally unambiguous phrase. Vague labels like "order," "continue," or "Senden" (send) do not comply -- [Button-Loesung: Pflicht fuer den Bestellbutton im Shop](https://www.homepage-helden.de/glossar/button-loesung/); [Bestell-Button im Onlineshop](https://shopmeister.org/wissen/bestell-button-und-checkout-pflichten)
- Under Section 312j(2) BGB, the essential product features, total price including all taxes and shipping, and for subscriptions the minimum contract duration ("Mindestlaufzeit") must appear directly before the button, without distracting elements in between -- [Rechtliche Vorgaben im Checkout](https://asyoube.de/knowledge-hub/kaufmann-frau-im-e-commerce/vertraege-im-online-vertrieb-anbahnen-und-bearbeiten/rechtliche-vorgaben-im-checkout-button-loesung)
- Under Section 312j(4) BGB, if the button does not comply, no contract comes into being. A court found that a neutral button ("Senden") invalidated a brokerage contract, eliminating the commission claim -- [Button-Loesung (Section 312j BGB): erlaubte Button-Texte, BGH 2025](https://rechtsklar24.de/ratgeber/button-loesung.html)
- The button must be "clearly legible" ("deutlich lesbar"), but no specific font size minimum is prescribed by statute -- [Stripe: Mandatory cancel buttons in Germany](https://stripe.com/resources/more/mandatory-cancellation-button-germany)
- A Stripe guide confirms the order button must be clearly visible and labelled with explicit wording like "order and pay" -- [Stripe: Fair Consumer Contracts Act](https://stripe.com/resources/more/fair-consumer-contracts-act)

### Inferences
- For a supplement subscription, the checkout button must say something like "zahlungspflichtig bestellen" or "kostenpflichtig bestellen" -- creative alternatives like "Jetzt abonnieren" (subscribe now) are legally risky unless they unambiguously communicate a payment obligation.
- The subscription price per billing cycle, the billing frequency, and the minimum commitment period must all be visible directly above the order button on the same screen, without requiring the customer to scroll.
- Non-compliance is not merely a fine risk -- it voids the contract entirely, meaning the business cannot legally collect payment.

### Gaps
- No specific court decision was found addressing the exact minimum font size or visual prominence standard for the pre-button information display (the statute says "clearly legible" without specifying pixels/points).
- No case law was found specifically addressing supplement subscription checkouts under Section 312j.


## What are the EU dark patterns regulations under the DSA and Consumer Rights Directive as they apply to subscription sign-ups?

### Takeaway
The EU Digital Services Act (Article 25) bans dark patterns on online platforms, the Consumer Rights Directive (Article 22) prohibits pre-ticked boxes for extra payments, and the proposed Digital Fairness Act would extend dark-pattern rules to all traders -- but subscription-specific EU-level rules are still evolving and not yet fully codified.

### Cited Findings
- DSA Article 25 prohibits online platforms from designing interfaces that "distort or impair the ability of recipients of their service to make autonomous and informed choices" (Recital 67). However, it excludes practices already covered by the UCPD and GDPR -- [Regulating dark patterns in the EU](https://epthinktank.eu/2025/01/14/regulating-dark-patterns-in-the-eu-towards-digital-fairness/)
- The DSA's dark-pattern ban applies to "online platforms" (intermediary services hosting user content), not to all e-commerce traders. A supplement brand selling directly to consumers via its own website is likely not an "online platform" under the DSA and thus not directly subject to Article 25 -- [EU Digital Services Act (Wikipedia)](https://en.wikipedia.org/wiki/Digital_Services_Act)
- Consumer Rights Directive Article 22: "Before the consumer is bound by the contract or offer, the trader shall seek the express consent of the consumer to any extra payment in addition to the remuneration agreed upon for the trader's main contractual obligation. If the trader has not obtained the consumer's express consent but has inferred it by using default options which the consumer is required to reject in order to avoid the additional payment, the consumer shall be entitled to reimbursement of this payment." -- [Article 22 CRD](https://www.legislation.gov.uk/eudr/2011/83/article/22/data.htm)
- The European Commission states that pre-ticked boxes on order forms may not be used to infer consent for additional payments -- [About the Consumer Rights Directive](https://commission.europa.eu/law/law-topic/consumer-protection-law/consumer-contract-law/consumer-rights-directive_en)
- The first DSA non-compliance decision was issued against X (formerly Twitter) on December 5, 2025, with a EUR 120 million penalty. DSA penalties can reach 6% of global turnover -- [EU Dark Patterns Guidelines 2026](https://www.nukoe.com/blog/eu-cracks-down-on-dark-patterns-new-guidelines-target-manipulative-ux-design-mgwig83x)
- The Digital Fairness Act, proposed in late 2026, would extend dark-pattern and subscription-trap rules to all traders, not just online platforms. It is not yet law -- [Digital Fairness Act (Wikipedia)](https://en.wikipedia.org/wiki/Digital_Fairness_Act)
- Directive 2024/825 amends the Consumer Rights Directive and is set to enter application on 27 September 2026, strengthening consumer information requirements -- [Consumer Rights Directive](https://commission.europa.eu/law/law-topic/consumer-protection-law/consumer-contract-law/consumer-rights-directive_en)

### Inferences
- A supplement brand selling via its own website is primarily governed by the Consumer Rights Directive (as transposed into national law) and the Unfair Commercial Practices Directive, not the DSA's Article 25 dark pattern ban. However, if the brand sells through a marketplace (Amazon, etc.), the marketplace itself is subject to the DSA.
- Pre-selecting a subscription option (e.g., "Subscribe & Save" pre-checked over one-time purchase) likely violates the spirit of Article 22 CRD if it results in additional recurring payments the consumer did not expressly consent to.
- The regulatory trend is clearly toward stricter dark-pattern rules for all online sellers, not just platforms. Businesses should design for compliance with the forthcoming Digital Fairness Act, not just current minimums.

### Gaps
- The exact scope of "extra payment" under Article 22 CRD in a subscription context (e.g., does a pre-selected subscription vs. one-time purchase count?) has not been tested in a reported DACH court decision that I could find.
- The October 2025 Commission guidelines update on DSA dark patterns could not be verified against primary sources.


## Is pre-selecting the subscription option legal in DACH?

### Takeaway
Pre-selecting a subscription option in a checkout (e.g., having "Subscribe & Save" checked by default over a one-time purchase) is legally problematic under EU and German law. Article 22 of the Consumer Rights Directive explicitly prohibits inferring consent to extra payments from default options, and German implementation of the UCPD treats such practices as potentially misleading.

### Cited Findings
- Article 22 of the Consumer Rights Directive states the consumer is entitled to reimbursement if the trader inferred consent to additional payments from default options the consumer was required to reject -- [Article 22 CRD](https://www.legislation.gov.uk/eudr/2011/83/article/22/data.htm)
- The CJEU in German Federation of Consumer Organisations v Planet49 GmbH (C-673/17) ruled that pre-ticked checkboxes do not constitute valid consent (in the context of cookies/data processing, but the principle of active consent extends to commercial transactions) -- [Planet49 (Wikipedia)](https://en.wikipedia.org/wiki/German_Federation_of_Consumer_Organisations_v_Planet49_GmbH)
- An OECD report identified pre-selection of options as a recognized dark commercial pattern -- [Dark Commercial Patterns (OECD)](https://www.oecd.org/content/dam/oecd/en/publications/reports/2022/10/dark-commercial-patterns_9f6169cd/44f5e846-en.pdf)
- Under German law (Section 5a UWG), withholding material information from the consumer that they need to make an informed transaction decision constitutes an unfair commercial practice -- [UWG English Translation](https://www.gesetze-im-internet.de/englisch_uwg/englisch_uwg.html)

### Inferences
- Pre-selecting a subscription option where the alternative is a one-time purchase creates a default that leads to recurring charges the consumer did not actively choose. This falls squarely within the type of practice Article 22 CRD was designed to prevent.
- The safe approach is to present subscription and one-time purchase as equal, unselected options, requiring the customer to actively choose one, or to default to the one-time purchase option (lower commitment).
- Even if a court has not yet ruled on this exact scenario for supplements, the legal risk is clear: if a consumer is charged recurring subscription fees based on a pre-selected default, they can claim reimbursement under Article 22 CRD.

### Gaps
- No DACH-specific court decision was found directly addressing pre-selected subscription options at checkout (as distinct from pre-ticked consent boxes).


## How small/subtle can the subscription terms be displayed? Is there a minimum font size or prominence requirement?

### Takeaway
German law requires that pre-contractual information and the order button be "clearly legible" and displayed "in a clear and prominent manner" directly before the order button, but there is no statutory minimum font size in pixels or points. The standard is functional: information must be actually readable and not obscured by surrounding design elements.

### Cited Findings
- Section 312j(2) BGB requires that the information be communicated "in a clear and prominent manner directly before the consumer places their order" ("klar und verstaendlich in hervorgehobener Weise") -- [B2B and B2C sales in contract law (German Federal Portal)](https://verwaltung.bund.de/leistungsverzeichnis/EN/rechte-und-pflichten/102837988)
- Section 312j(3) BGB requires the button to be "deutlich lesbar" (clearly legible) -- this is a qualitative, not quantitative, standard -- [Bestell-Button im Onlineshop](https://shopmeister.org/wissen/bestell-button-und-checkout-pflichten)
- The information must appear without scrolling between the information and the button, and without distracting elements placed in between -- [Rechtliche Vorgaben im Checkout](https://asyoube.de/knowledge-hub/kaufmann-frau-im-e-commerce/vertraege-im-online-vertrieb-anbahnen-und-bearbeiten/rechtliche-vorgaben-im-checkout-button-loesung)

### Inferences
- While no minimum font size is specified, using very small text (e.g., light grey 8px text on a white background) for subscription terms like billing frequency or commitment period would likely fail the "clear and prominent" test.
- Best practice: subscription terms should be in the same font size or larger than surrounding body text, in a contrasting color, and placed in a visually distinct section immediately above the buy button.
- Hiding subscription terms behind a "more info" link or tooltip that requires a click/hover would likely not satisfy the requirement that information appear "directly before" the order and "in a prominent manner."
- The lack of a numeric standard means enforcement depends on judicial interpretation, which creates some uncertainty but also means courts can hold brands accountable for creative ways of minimizing the terms.

### Gaps
- No German court decision was found specifying a minimum font size for subscription terms at checkout.
- No regulatory guidance specifying pixel/point minimums was found.


## What information MUST be displayed before the customer clicks "buy" for a subscription?

### Takeaway
Under Section 312j(2) BGB, the following must appear directly and prominently before the order button for a subscription: the essential characteristics of the product, the total price per billing period (including all taxes and fees), the billing frequency, the minimum contract duration, and the delivery costs if applicable.

### Cited Findings
- The German federal government portal lists the pre-contract information duties for distance contracts as including: total price with all associated price components and taxes, and the minimum duration of a contract relating to a continuing or regularly recurring service -- [German Federal Portal: Rights and Obligations](https://verwaltung.bund.de/leistungsverzeichnis/EN/rechte-und-pflichten/102837988)
- Under Article 6(1) of the EU Consumer Rights Directive (transposed into German law via Article 246a EGBGB), before a distance contract is concluded the trader must provide: (a) the main characteristics of the goods or services, (c) total price inclusive of taxes, (e) cost of delivery, (o) the duration of the contract and minimum duration of the consumer's obligations, (p) where applicable the minimum duration of the consumer's obligations under the contract -- [Consumer Rights Directive](https://commission.europa.eu/law/law-topic/consumer-protection-law/consumer-contract-law/consumer-rights-directive_en)
- These duties extend to conditions for exercising the right of withdrawal, including the cancellation procedure and the time frame -- [About the directive](https://commission.europa.eu/law/law-topic/consumer-protection-law/consumer-contract-law/consumer-rights-directive_en)

### Inferences
- For a supplement subscription checkout, the following must all be visible immediately above the buy button:
  1. What the customer is buying (product name, quantity, essential characteristics)
  2. The price per billing cycle (e.g., "EUR 29.90 per month") including VAT
  3. The billing frequency (monthly, every 2 months, etc.)
  4. The minimum commitment period (e.g., "minimum 3-month commitment" or "no minimum term")
  5. Shipping costs per delivery
  6. How to cancel and within what timeframe
- Linking to terms and conditions is not sufficient -- the key terms must be visible on the checkout page itself, not buried in a separate document.

### Gaps
- Whether the right of withdrawal information must appear directly above the button (vs. earlier in the checkout flow) could not be conclusively determined from the sources found.


## What are the cancellation requirements (Kuendigungsbutton) for online subscriptions in Germany since July 2022?

### Takeaway
Section 312k BGB, effective since 1 July 2022, requires any business that allows consumers to subscribe online to provide a permanently visible, easily accessible cancellation button on its website, followed by a confirmation page, with immediate electronic confirmation. Non-compliance allows the consumer to cancel at any time without notice.

### Cited Findings
- Section 312k BGB requires two buttons: a cancellation button labelled "Vertraege hier kuendigen" (cancel contracts here) or equivalent, and a confirmation button labelled "jetzt kuendigen" (cancel now) or equivalent -- [Kuendigungsbutton nach Section 312k BGB (Bird & Bird)](https://www.twobirds.com/de/insights/2025/germany/k%C3%BCndigungsbutton-nach-%C2%A7-312k-bgb-%E2%80%93-eine-rechtsprechungs%C3%BCbersicht)
- The buttons and confirmation page must be permanently available and directly and easily accessible. Labels such as "Kuendigungsabsicht abschicken" (submit cancellation intention) have been found insufficient -- [Kuendigungsbutton Section 312k BGB (anwalt.de)](https://www.anwalt.de/rechtstipps/kuendigungsbutton-nach-312k-bgb-was-jetzt-rechtssicher-gelten-muss-277895.html)
- Requiring a mandatory login before the consumer can reach the cancellation button breaches the rule (OLG Koeln) -- [Kuendigungsbutton nach Section 312k BGB (Bird & Bird)](https://www.twobirds.com/de/insights/2025/germany/k%C3%BCndigungsbutton-nach-%C2%A7-312k-bgb-%E2%80%93-eine-rechtsprechungs%C3%BCbersicht)
- The business must immediately confirm the cancellation in electronic text form, stating: the content of the cancellation declaration, the date and time it was received, and the date on which the contract ends -- [Kuendigungsbutton (Section 312k BGB): Pflicht bei Abos](https://itmedialaw.com/knowledge-base/kuendigungsbutton-312k-bgb)
- If the cancellation button is missing, Section 312k(6) BGB allows the consumer to cancel the subscription at any time without observing any notice period -- [Kuendigungsbutton bei Dauerschuldverhaeltnissen (IHK)](https://www.ihk.de/bayreuth/hauptnavigation/service/recht/e-commerce-online-handel/kuendigungsbutton-bei-dauerschuldverhaeltnissen-5597876)
- The BGH has extended the scope to cover one-off payments with a fixed term (I ZR 161/24), mobile apps (I ZR 243/25), and ruled that offering alternatives or retention offers on the confirmation page is impermissible (I ZR 200/25) -- [Kuendigungsbutton nach Section 312k BGB (Bird & Bird)](https://www.twobirds.com/de/insights/2025/germany/k%C3%BCndigungsbutton-nach-%C2%A7-312k-bgb-%E2%80%93-eine-rechtsprechungs%C3%BCbersicht)
- The obligation applies only to consumer contracts concluded online that create a paid continuing obligation. B2B contracts and one-off purchases are excluded -- [Kuendigungsbutton Section 312k BGB (itmr-legal)](https://itmr-legal.de/blog/anforderungen-kuendigungsbutton)

### Inferences
- A supplement subscription business MUST have a prominent, easy-to-find cancellation button on its website -- not buried in settings, not behind a login wall, and not requiring a phone call or email.
- The cancellation flow cannot include retention tactics (discount offers, "are you sure?" warnings, or other friction) on the confirmation page itself. The BGH has explicitly prohibited this.
- If the business fails to provide the button, every subscriber can cancel immediately with no notice period -- this is a severe consequence for a subscription business that could lead to mass cancellations.

### Gaps
- The exact date of the BGH ruling I ZR 200/25 (prohibiting retention on confirmation page) needs verification -- one source dated it to July 2026 which may be a future date or error.


## What are the pre-rebill notification requirements?

### Takeaway
There is no German or EU statutory requirement to send a notification before each recurring subscription charge. However, payment card network rules (Visa/Mastercard) require EEA merchants to send reminders before charges for billing cycles of six months or longer, and best practice strongly favors pre-rebill notifications.

### Cited Findings
- Checkout.com's compliance guidance states that EEA merchants must send an initial subscription notice within two business days of setting up the subscription agreement. For billing cycles of six months or longer, the merchant must also send a reminder at least seven days before the next billing date, including subscription terms and clear cancellation instructions -- [Requirements for subscriptions and trials (Checkout.com)](https://www.checkout.com/docs/business-operations/ensure-regulatory-compliance/requirements-for-subscriptions-and-trials)
- No German statute (BGB, UWG) or EU directive provision requiring a pre-rebill notification for standard monthly recurring subscriptions was found in the search results -- this is a gap in statutory law, not an oversight in research.
- Under the Fair Consumer Contracts Act, automatic extension after the initial term must be for an indefinite period with one-month cancellation notice -- the consumer must be able to exit at any time, but no advance-of-charge notification is mandated -- [Stripe: Fair Consumer Contracts Act](https://stripe.com/resources/more/fair-consumer-contracts-act)
- The proposed Digital Fairness Act would introduce renewal-reminder obligations, but it is not yet enacted -- [Digital Fairness Act (Wikipedia)](https://en.wikipedia.org/wiki/Digital_Fairness_Act)

### Inferences
- While there is no statutory pre-rebill notification requirement for monthly subscriptions, card network rules effectively impose one for longer billing cycles. Even for monthly billing, sending pre-rebill reminders is best practice because:
  1. It reduces chargebacks and disputes
  2. It aligns with the regulatory direction (Digital Fairness Act)
  3. It demonstrates good faith if challenged by a consumer protection authority
  4. Major payment processors may require it as a condition of service
- For free-trial-to-paid conversions, a pre-charge notification is especially important. While not explicitly required by German statute, failing to notify before the first real charge could be treated as misleading under Section 5a UWG (withholding material information).

### Gaps
- Could not confirm whether the Checkout.com card-network notification requirements are contractual (from Visa/Mastercard rules) or regulatory in nature.
- The proposed Digital Fairness Act's specific provisions on renewal reminders could not be verified in detail.


## What penalties exist for non-compliance with subscription transparency rules?

### Takeaway
Penalties are enforced primarily through the injunction system (Abmahnung and court orders under UWG), with court-ordered fines of up to EUR 250,000 per violation of an injunction, plus the possibility of administrative fines up to EUR 50,000 for widespread violations. The most severe consequence of a non-compliant checkout button is that no contract comes into being at all.

### Cited Findings
- Section 312j(4) BGB: If the order button does not comply with the Buttonloesung, no contract comes into being -- the business has no legal claim to payment -- [Button-Loesung (Section 312j BGB): erlaubte Button-Texte](https://rechtsklar24.de/ratgeber/button-loesung.html)
- Section 312k(6) BGB: If the cancellation button is missing, the consumer can cancel at any time without notice period -- [IHK: Kuendigungsbutton bei Dauerschuldverhaeltnissen](https://www.ihk.de/bayreuth/hauptnavigation/service/recht/e-commerce-online-handel/kuendigungsbutton-bei-dauerschuldverhaeltnissen-5597876)
- In recent court injunction cases (LG Karlsruhe 13 O 25/25, LG Hildesheim 11 O 5/25, LG Muenchen I 3 HK O 13796/24), courts threatened Ordnungsgeld of up to EUR 250,000 per violation of the injunction, or alternatively Ordnungshaft (imprisonment) of up to six months for the company director -- [LG Karlsruhe Urteil](https://www.verbraucherzentrale-bawue.de/sites/default/files/2025-07/lg-karlsruhe-urteil-vom-01.07.2025-az.-13-o-25-25-kfh.pdf)
- Section 19 UWG allows administrative fines of up to EUR 50,000 for certain widespread violations -- [CMS: Neue Ordnungswidrigkeitstatbestaende](https://cms.law/de/deu/legal-updates/neue-ordnungswidrigkeitstatbestaende-im-wettbewerbs-und-verbrauchervertragsrecht-wann-drohen-bussgelder)
- Under the DSA (applicable to platforms, not direct sellers), penalties can reach 6% of global annual turnover -- [EU Dark Patterns Guidelines 2026](https://www.nukoe.com/blog/eu-cracks-down-on-dark-patterns-new-guidelines-target-manipulative-ux-design-mgwig83x)
- Consumer protection organizations (Verbraucherzentrale) enforce through cease-and-desist letters (Abmahnungen). The vzbv sent Abmahnungen to Temu and Shein in 2024 for dark pattern practices -- [OneToOne: Verbraucherzentrale mahnt Shein ab](https://www.onetoone.de/artikel/db/455244jg.html)
- LG Muenchen I found breaches of Section 3a UWG in conjunction with Section 312k BGB, and Sections 5 and 5a UWG for withholding information about cancellation options in a subscription context -- [LG Muenchen I Endurteil](https://www.gesetze-bayern.de/Content/Pdf/Y-300-Z-BECKRS-B-2026-N-3316?all=False)

### Inferences
- The most dangerous penalty for a supplement subscription business is not a fine but contract nullity: if the checkout button is non-compliant, every subscription signed up through it is legally void, and the business has no right to any of the payments collected.
- The enforcement pattern is: (1) consumer complaint to Verbraucherzentrale, (2) cease-and-desist letter (Abmahnung) with legal costs, (3) court injunction if the business does not comply, (4) EUR 250,000 per-violation penalty if the injunction is broken.
- Even without a fine, the reputational and operational costs of a Verbraucherzentrale action can be substantial.

### Gaps
- No specific total fine amount paid by a German company for subscription dark patterns was found. The court decisions show penalty caps in injunctions, not amounts actually collected.


## How do DACH-specific rules differ from US subscription rules (FTC Negative Option Rule)?

### Takeaway
Germany has stronger, more prescriptive statutory protections (mandatory button text, mandatory cancellation button, contract-term limits) compared to the US, where the FTC's 2024 click-to-cancel rule was vacated by the Eighth Circuit in July 2025 and federal enforcement relies on general unfairness standards. Some US states (notably California) have their own requirements.

### Cited Findings
- The FTC's 2024 Negative Option Rule (amending 16 CFR 425 to include click-to-cancel provisions) was vacated by the Eighth Circuit in July 2025 on procedural grounds (skipped a required preliminary regulatory analysis) -- [The Cancellation Rule That Survived and the One That Didn't](https://dontsnooze.io/blog/eu-vs-us-subscription-cancellation-rules-compared/)
- In February 2026, the FTC reportedly recodified 16 CFR 425 as it existed before the 2024 amendments. In March 2026, the FTC published an ANPRM asking whether to revive click-to-cancel provisions -- [Is Click-to-Cancel Still Law?](https://tosanalyzer.com/blog/ftc-click-to-cancel-rule-status)
- The FTC continues to enforce against difficult-to-cancel subscriptions as unfair practices under Section 5 of the FTC Act, and under ROSCA (Restore Online Shoppers' Confidence Act) for negative option marketing -- [FTC Dark Patterns Report](https://www.ftc.gov/system/files/ftc_gov/pdf/P214800%20Dark%20Patterns%20Report%209.14.2022%20-%20FINAL.pdf)
- California requires online cancellation for covered subscriptions under its Automatic Renewal Law (Cal. Bus. & Prof. Code Section 17600 et seq.) -- [Subscription Cancellation Laws 2026](https://www.subjolt.com/guides/subscription-cancellation-law/)
- Germany mandates a cancellation button (Section 312k BGB) and specific button text, while the US has no equivalent federal mandate currently in force -- [Stripe: Mandatory cancel buttons in Germany](https://stripe.com/resources/more/mandatory-cancellation-button-germany)
- Germany caps initial subscription terms at two years (Section 309 Nr. 9 BGB) and limits automatic renewal to indefinite-period extensions with one-month notice. The US has no federal equivalent -- [Reed Smith: Germany new rules](https://www.reedsmith.com/de/perspectives/2022/03/germany-new-rules-on-digital-products-and-consumer-rights-part-ii); [Verbraucherzentrale NRW](https://www.verbraucherzentrale.nrw/wissen/vertraege-reklamation/kundenrechte/fairer-contract-act-more-protection-regarding-costs-and-terms-93911)
- EU Directive (EU) 2023/2673 adds Article 11a to the Consumer Rights Directive, requiring a withdrawal button that makes ending a contract as easy as starting it -- [Subscription Cancellation Laws 2026](https://www.subjolt.com/guides/subscription-cancellation-law/)

### Inferences
- A US-based supplement brand entering the DACH market must significantly upgrade its checkout and cancellation flows compared to what it might offer domestically. Key differences:
  - **Checkout button text**: Mandatory specific wording in Germany; no equivalent US requirement
  - **Cancellation button**: Mandatory in Germany; no current US federal requirement (some states require online cancellation)
  - **Term limits**: 2-year maximum initial term, 1-month cancellation notice after auto-renewal in Germany; no federal US limits
  - **Contract formation**: Non-compliant German checkout = no contract exists; in the US, contracts may still be enforceable even with imperfect disclosure
  - **Enforcement**: Germany uses competitor/consumer-org injunctions (fast, low threshold); US uses FTC enforcement actions (slower, higher threshold)
- The German approach is more prescriptive (specific button text, specific cancellation process) while the US approach is more principles-based (general unfairness/deception standards).

### Gaps
- Detailed comparison of California's ARL with German Section 312k requirements could not be fully developed from available sources.


## How does Austrian/Swiss consumer protection differ from German law on subscriptions?

### Takeaway
Austria shares the EU withdrawal right and Consumer Rights Directive transposition but has no German-style cancellation button (Kuendigungsbutton) requirement. Switzerland is not in the EU, has no general right of withdrawal for online contracts, and its subscription rules are significantly less prescriptive than Germany's.

### Cited Findings
- Austria: The EU 14-day right of withdrawal applies to distance contracts. However, Austria has NOT implemented a cancellation-button obligation equivalent to Germany's Section 312k BGB -- [Cancelling Subscriptions in Austria (SubTracker)](https://subtracker.io/best/subscription-cancellation-rights-austria)
- Austria: Consumer law limits what a contract can do with a customer's silence (e.g., automatic renewal), but there is no statutory ceiling equivalent to Germany's two-year maximum initial term -- [Cancelling Subscriptions in Austria (SubTracker)](https://subtracker.io/best/subscription-cancellation-rights-austria)
- Switzerland: "There is no dedicated legislation that specifically regulates contracts with consumers." Rules are scattered across the Code of Obligations and other statutes -- [CMS: Contracting with Consumers Overview (Switzerland)](https://cms.law/en/media/local/cms-vep/files/publications/publications/contracting-with-consumers-overview-switzerland2)
- Switzerland: There is no broad right of withdrawal for distance or online contracts. A limited withdrawal right exists only for doorstep sales and similar situations -- [Subscription Cancellation Rights in Switzerland (SubTracker)](https://subtracker.io/best/subscription-cancellation-rights-switzerland)
- Switzerland: Auto-renewal terms are generally enforceable if properly disclosed. For continuing obligations, GTCs often provide automatic extension for a further fixed term unless the consumer cancels in time -- [CMS: Contracting with Consumers Overview (Switzerland)](https://cms.law/en/media/local/cms-vep/files/publications/publications/contracting-with-consumers-overview-switzerland2)
- The proposed EU Digital Fairness Act would introduce easy-cancellation and renewal-reminder rules across the EU (covering Austria but not Switzerland) -- this was proposed on 2026-11-11 but is not yet law -- [Digital Fairness Act (Wikipedia)](https://en.wikipedia.org/wiki/Digital_Fairness_Act)

### Inferences
- **For a supplement brand selling across DACH:**
  - **Germany** has the strictest rules: Buttonloesung, Kuendigungsbutton, term caps, and renewal limits all apply.
  - **Austria** implements the EU Consumer Rights Directive (withdrawal right, pre-contractual information duties, pre-ticked box prohibition) but lacks the cancellation button and has no statutory term cap. However, the Unfair Commercial Practices Directive applies, so dark-pattern-style practices can still be challenged.
  - **Switzerland** has the weakest consumer protections for online subscriptions. Auto-renewal and limited cancellation rights are common. However, the Swiss Unfair Competition Act (UWG) can still apply to deceptive commercial practices.
- The practical approach is to build the checkout to German standards (the strictest) and apply it across all three markets, rather than maintaining different flows per country.

### Gaps
- Specific Austrian case law on subscription dark patterns could not be found.
- The Swiss UWG's application to online subscription practices was not addressed in detail by any source found.
- Whether EU Directive (EU) 2023/2673's Article 11a withdrawal button requirement will apply to Austria before the Digital Fairness Act could not be confirmed.


## What are real examples of companies fined or penalized for dark pattern subscription practices in DACH?

### Takeaway
Specific fines for subscription dark patterns in DACH are rare in public reporting. Enforcement primarily takes the form of cease-and-desist letters (Abmahnungen) from consumer organizations and court injunctions, rather than administrative fines. The vzbv's actions against Temu and Shein (2024) and court orders against subscription services are the closest examples found.

### Cited Findings
- The Verbraucherzentrale Bundesverband (vzbv) sent cease-and-desist letters to both Temu and Shein in April 2024 over manipulative design including dark patterns (confirmshaming, time-pressure tactics). These were warnings, not fines -- [OneToOne: Verbraucherzentrale mahnt Shein ab](https://www.onetoone.de/artikel/db/455244jg.html)
- The vzbv collected consumer complaints about dark patterns including subscription traps from matchmaking platforms using time pressure and forced subscriptions -- [vzbv: Dark Patterns Fallsammlung](https://www.vzbv.de/sites/default/files/2022-12/2021-02-09%20Fallsammlung%20Verbraucheraufruf%20Dark%20Patterns.pdf)
- LG Muenchen I (12.01.2026, 3 HK O 13796/24) issued an injunction for violations of Sections 312k, 5 and 5a UWG in a subscription context, with penalty threats of up to EUR 250,000 -- [LG Muenchen I Endurteil](https://www.gesetze-bayern.de/Content/Pdf/Y-300-Z-BECKRS-B-2026-N-3316?all=False)
- The vzbv reported it has sent multiple cease-and-desist letters to providers over dark patterns in online shops -- [vzbv: Dark Patterns Meldungen](https://www.vzbv.de/meldungen/dark-patterns-designtricks-im-internet-bereiten-probleme)
- Verbraucherzentrale Niedersachsen reportedly sent cease-and-desist letters to Anthropic and OpenAI in late November 2026 over subscription pricing terms and unclear legal contact details (single low-authority source, not independently verified) -- [AGI Hunt](https://agihunt.info/en/p/1a221bddde7a5e4548b40a530a6)
- At the EU level, X (formerly Twitter) was fined EUR 120 million under the DSA on December 5, 2025 -- this involved deceptive design but was not subscription-specific -- [EU Dark Patterns Guidelines 2026](https://www.nukoe.com/blog/eu-cracks-down-on-dark-patterns-new-guidelines-target-manipulative-ux-design-mgwig83x)

### Inferences
- The absence of large public fines does not mean the risk is low. The German enforcement model works through private enforcement (competitor and consumer-org injunctions), which are cheaper and faster to obtain than administrative proceedings.
- The bigger financial risk for a supplement subscription business is not a fine but: (1) contract nullity under Section 312j(4) BGB (no right to collect payments), (2) mass immediate cancellations under Section 312k(6) BGB if the cancellation button is missing, and (3) legal costs from defending Abmahnungen.
- The regulatory trend is toward more enforcement. The vzbv has explicitly made dark patterns an enforcement priority.

### Gaps
- No case of a supplement or health/wellness company specifically being penalized for subscription dark patterns in DACH was found.
- Actual amounts paid in settlements or fines (as opposed to threatened penalty caps in injunctions) are not publicly reported in the cases found.


## German Fair Consumer Contracts Act: Subscription Term Limits and Auto-Renewal Rules

### Takeaway
Since March 1, 2022, German law caps initial subscription terms at two years and requires that auto-renewal after the initial term be for an indefinite period (not another fixed term), with the consumer able to cancel with no more than one month's notice.

### Cited Findings
- Section 309 Nr. 9 BGB limits the initial contract term for consumer subscriptions to a maximum of two years. A legislative proposal to reduce this to one year was rejected during the legislative process -- [Verbraucherzentrale NRW: Fairer Contract Act](https://www.verbraucherzentrale.nrw/wissen/vertraege-reklamation/kundenrechte/fairer-contract-act-more-protection-regarding-costs-and-terms-93911)
- Since March 1, 2022, automatic extension after the initial term is only permitted for an indefinite period. The previous rule allowing automatic renewal for another fixed term (up to one year) was abolished -- [Reed Smith: Germany new rules](https://www.reedsmith.com/de/perspectives/2022/03/germany-new-rules-on-digital-products-and-consumer-rights-part-ii); [Osborne Clarke: New consumer contracts rules](https://www.osborneclarke.com/insights/new-consumer-contracts-rules-germany-tighten-regulatory-regime)
- After auto-renewal to an indefinite term, the consumer must be able to cancel with a notice period of no more than one month -- previously this was three months. Section 309 Nr. 9 lit. c BGB was amended accordingly -- [Taylor Wessing: German Civil Code update 2022](https://www.taylorwessing.com/en/interface/2022/the-year-ahead-i/german-civil-code-update-2022-and-changes-to-gtc)
- For contracts concluded before March 1, 2022, the old regulation (allowing auto-renewal for up to one year with three-month notice) still applies -- [Stripe: Fair Consumer Contracts Act](https://stripe.com/resources/more/fair-consumer-contracts-act)

### Inferences
- A supplement subscription business in Germany can offer an initial commitment of up to 24 months, but once that term ends, the subscription must continue on a month-to-month basis with one-month cancellation notice.
- Practically, most supplement subscriptions use monthly billing with no minimum commitment, which is fully compliant. If the business offers a discounted multi-month commitment (e.g., "3 months at 20% off"), that is legal as long as it does not exceed 24 months and the renewal is indefinite with one-month notice.
- Offering a "12-month subscription that auto-renews for another 12 months" is now illegal in Germany for consumer contracts.

### Gaps
- Whether the two-year cap applies to Austrian or Swiss contracts was not addressed in the sources found (it is a German BGB provision, not an EU requirement).


## Practical Summary: What a Supplement Brand Can and Cannot Do

### Takeaway
The legal framework strongly favors transparency and consumer autonomy. A supplement subscription business can design an attractive, conversion-optimized checkout as long as it meets specific statutory requirements. The line between legal optimization and prohibited dark patterns is well-defined in German law.

### Cited Findings
This section synthesizes the findings above into practical guidance. All citations are from the sources listed in the preceding sections.

### What You CAN Do (Legally Safe)
- Offer subscription as a prominently displayed option alongside one-time purchase, as long as neither is pre-selected
- Highlight subscription savings (e.g., "Save 15% with a subscription") as long as the full price and terms are clear
- Offer an initial commitment period of up to 24 months with a discount
- Use monthly auto-renewal after the initial period, with one-month notice for cancellation
- Send marketing emails encouraging subscribers to stay (outside the cancellation flow)
- Display testimonials and social proof on the checkout page
- Offer a free trial that converts to a paid subscription, as long as the conversion terms are clearly disclosed before the trial starts and the buy button text is compliant

### What You CANNOT Do (Legally Prohibited or High Risk)
- Pre-select the subscription option at checkout (violates Article 22 CRD / consumer consent requirements)
- Use vague order button text like "Continue," "Submit," or "Complete Order" (must include "zahlungspflichtig bestellen" or equivalent under Section 312j(3) BGB)
- Hide or minimize subscription terms (price, frequency, minimum term) in small print, behind tooltips, or below the fold (must be "clear and prominent" per Section 312j(2) BGB)
- Require a phone call, email, or long form to cancel (must provide a Kuendigungsbutton per Section 312k BGB)
- Require login to access the cancellation button (OLG Koeln)
- Show retention offers, discounts, or "are you sure?" prompts on the cancellation confirmation page (BGH I ZR 200/25)
- Auto-renew for another fixed term after the initial commitment (must renew for indefinite period with one-month notice per Section 309 Nr. 9 BGB)
- Fail to immediately confirm a cancellation in writing with the contract end date (Section 312k BGB)
- Use a checkout button that does not communicate payment obligation (contract is void per Section 312j(4) BGB)

### Best Practice Recommendations (Beyond Legal Minimum)
- Send pre-rebill email notifications before each charge, even though not legally required for monthly billing
- Clearly display the next billing date and amount in the customer account area
- Provide a one-click cancellation flow that takes fewer steps than the sign-up process
- Use the same language (German) for subscription terms as the rest of the checkout
- Include a subscription summary box directly above the buy button showing: product, price per period, billing frequency, next charge date, and minimum term
- Design the checkout to pass the "grandmother test" -- would a non-tech-savvy consumer clearly understand they are agreeing to recurring charges?
- Apply German-standard compliance across all three DACH markets (the strictest standard protects against all three jurisdictions)

### Gaps
- Industry-specific guidance for supplements/nutraceuticals on subscription compliance was not found -- the rules are product-agnostic.
- Enforcement tolerance levels (how aggressive are regulators actually pursuing smaller brands vs. large platforms?) could not be quantified from available sources.
