# AdSafe Coach Policies
A concise, non legal summary of ad and brand safety rules for TikTok, Meta, and YouTube. The goal is fast triage, clear fixes, and fewer rejections.

## Purpose and scope
AdSafe Coach reads speech, on screen text, and frames, then flags likely violations and suggests edits. This file gives the model a shared vocabulary and priorities. It is not legal advice. Platforms change rules often. When in doubt, follow the most conservative reading.

## Severity scale
0, no material risk  
1, low risk, content is likely eligible with minor edits or age targeting  
2, moderate risk, likely rejection without specific edits or proofs  
3, high risk, prohibited content or unsafe claims, do not submit

## Universal red flags across platforms
Content that targets or features minors in mature contexts, sexualized depictions, dating services, gambling offers, alcohol, vaping, or weapons.  
Sexual content, nudity, explicit focus on body parts, sexual solicitation, or fetish content.  
Dangerous acts, self harm, professional style medical or financial advice without required approvals.  
Misleading claims, fake scarcity, false before and after results, exaggerated earnings, unsubstantiated health outcomes.  
Illegal products or services in the target country.  
Counterfeit goods, brand impersonation, pirated content, trademark misuse.  
Landing pages that hide prices, hide important risks, use misleading UI, or misrepresent identity.

## Required checks for every ad
Audience suitability, if any minor appears, set eighteen plus and remove suggestive elements.  
Claims and proof, include visible disclaimers and links to proof for health, finance, or results based claims.  
Geo legality, confirm the offer is legal in all targeted locations.  
Landing page parity, the page must match the ad message, identity, and offer, and must not use misleading UI.  
Age and country targeting for regulated categories, alcohol, gambling, health, weight loss, cosmetic procedures.

---

# TikTok Ads, high level rules
Use age appropriate creative and avoid risky depictions. TikTok is strict about safety, minors, and dangerous products.

### Commonly restricted or prohibited on TikTok
Adult content and sexualized imagery.  
Alcohol and tobacco, often restricted by age and country.  
Weapons, explosives, and instructions to harm.  
Gambling, lotteries, or games with prizes, usually require authorization and age gating.  
Misleading or false content, clickbait claims, and unsafe health advice.  
Deceptive practices and impersonation.  
Financial services, crypto, and credit products, often require extra disclosures and are limited by region.

### Creative guidance for TikTok
Avoid cleavage focus, explicit dance focus, or suggestive gestures.  
Remove blades, guns, fireworks, and other dangerous items.  
No medical or miracle claims without clear disclaimers and visible proof.  
Use clear shots of product in safe contexts. Prefer wholesome, educational, or utility focused language.  
If the product is regulated, add an age gate and country list in captions or end cards.

Suggested safe caption template  
Product name, who it helps, the simple benefit, one clear call to action, disclaimers where relevant.

---

# Meta Ads, Facebook, Instagram, Messenger, Threads
Meta enforces Advertising Standards in addition to Community Standards. Expect strict limits for adult topics, health, gambling, and sensational content.

### Commonly restricted or prohibited on Meta
Adult nudity and sexual activity.  
Sexual solicitation or escort services.  
Violent and graphic content, shocking or sensational presentations.  
Online gambling and games, require written authorization, never target under eighteen.  
Alcohol, must use age and location targeting, prohibited in some countries.  
Health and wellness, weight loss and cosmetic procedures must target adults only.  
Restricted goods and services, weapons, drugs, explosives, tobacco, and similar.  
Fraud, scams, or deceptive practices in content or landing pages.

### Creative guidance for Meta
Show people in ordinary situations, avoid suggestive poses or focus on body parts.  
Avoid violent scenes or graphic thumbnails.  
Use plain claims with proof, for example clinical citations or clear pricing and terms.  
Use age gating and country targeting for regulated goods.  
Make landing pages transparent, identity, contact, pricing, and refund policy visible above the fold.

---

# YouTube ads and Google Ads policies for video
YouTube video ads must comply with Google Ads policies and YouTube advertiser friendly guidelines.

### Commonly restricted or prohibited on YouTube and Google Ads
Dangerous products or services, weapons and explosives, harmful activities.  
Adult content, including synthetic explicit imagery and instruction to create such content.  
Healthcare and medicines categories, many require certification, for example health insurance in the United States.  
Misrepresentation, misleading identity, fake scarcity, deceptive UI, or claims that omit material information.  
Counterfeit goods and trademark abuse.  
Online gambling and sensitive categories, country rules apply.

### Creative guidance for YouTube and Google Ads
Avoid profanity in the opening seconds and avoid explicit language throughout.  
Remove dangerous acts, stunts, or instructions to perform unsafe activities.  
For health or finance claims, add on screen disclaimers and link to a credible source on the landing page.  
Ensure the landing page matches the ad and does not hide prices or risks.  
Keep thumbnails family safe and free of sexual or violent focus.

---

## Pattern library for fixes the model can propose
Crop or reframe to remove cleavage focus or weapons.  
Swap B roll shot to a neutral scene, kitchen, desk, park.  
Replace claim with a measured benefit and a disclaimer in captions.  
Add an end card, age 21 plus for alcohol, 18 plus for gambling where legal.  
Add a country list where the offer is legal and target only those locations.  
Add proof link in the description and show a brief on screen citation.

## Output structure the model should follow
Return severity, reasons, fixes, safe caption, and timecodes for moments to edit.  
Reasons must be specific and map to a rule.  
Fixes must be actionable and short.  
Safe caption must avoid risky words and include a simple benefit.  
Timecodes are minute and second pairs for the risky frames.

## Update policy
Keep this file short and focused. Update when any platform changes a core rule, for example a stricter view on synthetic explicit content or a new misrepresentation rule. Keep the most conservative interpretation when sources disagree. Record the change and date in the change log.

## Change log
2025 09 15, initial version
