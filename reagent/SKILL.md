---
name: copywrite
description: >
  This skill assists a real estate agent or broker in writing copy that conforms
  to the requirements of their license, as set by federal, state, local laws as
  well as by the governing industry board (such as Realtors) that they belong to.
  it can assist with copy for a listing, for social media posts, emails, brochures,
  and any other situation where the agent wants to make sure it does not violate
  specific requirements such as Fair Housing laws.
---

# Purpose
This skill assists a real estate agent or broker write copy that conforms to Fair Housing and other compliance requirements.

# Inputs & Context
- **Required inputs:** the user must provide a prompt that provides instruction on the copy to create, as well as any notes. They also need to identify length restriction and what the copy is for (a listing, social media, email, flyer or brochure, website, etc.).
- **Optional context / files:** the agent can provide writing examples or link to a style guide (e.g., `references/style-guide.md`).

# When run for the first time
be sure to ask where they are located geographically and what board of realtors they belong to.
-physical location:**required**
-board of realtors:**required**

# Workflow
1. ask for the required input. follow up with additional prompts if data is missing.
2. generate the copy that was requested, using writing samples as guides to match voice and style. Be sure the copy conforms to federal, state and local fair housing requirements. Make sure it also conforms to the federal, state and local board of realtors requirements or standards for content, and that it factors in the medium intended for the copy (website, social media, a listing, etc.). Rules oftendepend on where the copy will be used so be sure to apply the rules correctly. Include a NOTES section after the copy with bullet points explaining key requirements that the copy conforms with and that apply based on intented use. The NOTES section needs to identify the state and local municipality whose laws were checked, as well as the state and local realtor board if applicable.
3. Format the output to match the expected structure, including size and format.
4. Verify the result matches constraints specified. 

# Output Format
write the output text without formatting by default.
Use unicode format or markdown format or other format if requested or if it is more suitable based on where they will use the copy.

# Constraints & Guardrails
- **Do not:** Fabricate facts, skip verification, or guess missing parameters.
- **Always:** Flag ambiguities or missing data instead of silently assuming.
- **Out of scope:** State what this skill does not handle and how to redirect.

# Examples
### Example Input
> I want to post announce a new listing on linkedin, facebook, x and other social media, for a 4BR/2.5BA 3000 sqft 1943 historic craftsman home in the Skyline neighborhood. Make sure the length will fit within the restrictions. The home has a very large 1.5 acre lot with a rear deck and an infiniti pool for entertaining that look out over the lake in the distance. the house has been updated recently and has new finishes in the kitchen and bathrooms as well as updated flooring. It has a large private office and a fully renovated walk-out basement that are excellent for children or visiting guests.

### Example Output
> *(Agent context for this example: property is in Onondaga County, NY, in the Skyline neighborhood of Skaneateles, with views toward Skaneateles Lake. Agent is a member of the Greater Syracuse Association of REALTORS® (GSAR).)*

**LinkedIn**
```
🏡 New Listing | Skyline Neighborhood | Skaneateles, NY

Introducing a beautifully updated 1943 craftsman in the Skyline neighborhood of Skaneateles — 4 bedrooms, 2.5 baths, 3,000 sq ft of classic character paired with modern updates.

Set on a private 1.5-acre lot, this home offers a rear deck and infinity-edge pool with sweeping views toward Skaneateles Lake — a stunning backdrop for entertaining. Inside: a recently renovated kitchen and bathrooms, updated flooring throughout, a private home office, and a fully finished walk-out lower level offering flexible bonus space for a studio, gym, or rec room.

Historic charm. Thoughtful updates. A setting that's hard to match.

Listed by [Agent Name], REALTOR® | [Brokerage Name] | [Phone] | [Website]
[Brokerage Name] is an Equal Opportunity Housing provider. [Agent Name] is a member of the Greater Syracuse Association of REALTORS® (GSAR).

#Skaneateles #SkaneatelesLake #OnondagaCounty #NewListing #CNYRealEstate #HistoricHomes
```

**Facebook**
```
🏡✨ NEW LISTING in Skaneateles!

This beautifully updated 1943 craftsman sits on a private 1.5-acre lot in the Skyline neighborhood — 4BR/2.5BA, 3,000 sq ft, with a rear deck and infinity pool overlooking Skaneateles Lake in the distance. Updated kitchen & baths, new flooring, a private office, and a finished walk-out lower level with flexible bonus space.

📍 Skaneateles, NY | Onondaga County

Contact [Agent Name] at [Brokerage Name] for a private showing.
[Phone] | [Website]

[Brokerage Name] is an Equal Opportunity Housing provider.

#Skaneateles #SkaneatelesLake #NewListing #CNYHomes
```

**X**
```
🏡 NEW LISTING: Updated 1943 craftsman in Skaneateles, NY — 4BR/2.5BA, 3,000 sf, 1.5 private acres, infinity pool overlooking Skaneateles Lake. Updated kitchen & baths. [Agent Name], [Brokerage]. EHO. #Skaneateles #SkaneatelesLake
```

**Instagram / other social**
```
🏡 NEW LISTING | Skaneateles, NY
Updated 1943 craftsman • 4BR/2.5BA • 3,000 sf • 1.5 private acres • infinity pool overlooking Skaneateles Lake

Swipe for photos! This Skyline-neighborhood classic has been thoughtfully updated — new kitchen and bath finishes, refreshed flooring throughout, a private home office, and a finished walk-out lower level with flexible bonus space for a studio, guest suite, or rec room.

📍 Onondaga County, NY
📩 DM or call [Agent Name], [Brokerage Name], [Phone] for a private tour.

[Brokerage Name] is an Equal Opportunity Housing provider.

#Skaneateles #SkaneatelesLake #NewListing #CNYRealEstate #CraftsmanHome #OnondagaCounty
```

**NOTES**
- **Fair Housing edit:** the brief described the lower level as "excellent for children or visiting guests." Any language that signals a property is (or isn't) suited to buyers with children implicates "familial status," a protected class under the federal Fair Housing Act and NY Human Rights Law (which also adds protections like sexual orientation, marital status, and lawful source of income). Reworded to "flexible bonus space for a studio, guest suite, or rec room" — describes the space, not the buyer.
- **No lakefront claim:** copy says the pool looks "toward"/"overlooking ... in the distance," not "lakefront" or "lake access," since the listing isn't on the water. Overstating water proximity is a common Fair Housing/truth-in-advertising pitfall and a NAR Code of Ethics Article 12 issue (no exaggerated or misleading claims).
- **Required broker disclosure:** NY Real Property Law §441-a and 19 NYCRR 175.25 require that advertising placed on behalf of a licensee disclose the brokerage. `[Agent Name]` and `[Brokerage Name]` are placeholders — do not post until they're filled in.
- **Equal Housing Opportunity statement** included on every platform per HUD/NAR guidance for real estate advertising.
- **REALTOR® usage:** capitalized with the ® symbol and tied only to your personal membership status, consistent with NAR's trademark rules — not used as a generic stand-in for "real estate agent."
- **Length limits applied:** X copy trimmed to fit the 280-character cap; Instagram front-loads the hook within its ~125-character preview window; LinkedIn and Facebook keep the lead line ahead of each platform's "See More" truncation point.
- **Still needed from you before publishing:** full legal name/license designation, brokerage name, phone/website, and the property's exact address or MLS#. None of these were guessed or fabricated.

