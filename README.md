# PickArt Project

*This project traces a response to an underperforming website: first an operating publishing system, then a bounded campaign experiment, and finally a proposed redesign. Each phase answers a different question.*

PickArt (pickart.co.uk) aims to be a high-end shop for limited-edition music photography prints. I know the owner through our mutual work with the Birmingham band UB40. He asked for my advice about his business idea because the website he had paid to have built had been languishing in the doldrums for five years.

![Screenshot of the existing PickArt homepage](assets/evidence/pickart-existing-homepage.png)

<br><br>

I researched the market for exclusive, high-end archival prints and looked at what other sellers were doing. I concluded that his website was stale and that its offer lacked a clear marketing philosophy. This may have been because the original site owner had settled on what was, in effect, an e-commerce template. That approach could not work for his offer, so I treated him as a client and explained my thinking this way.

I used MoSCoW categories as an analogy for household purchasing decisions:

- **MUST HAVES:** A refrigerator, a cooker.
- **SHOULD HAVES:** A dishwasher, a laundry dryer.
- **COULD HAVES:** A fine vase or a piece of fine art for the wall.
- **WON'T HAVE:** A leaky roof, for example.

I persuaded him that his offer belonged in the “Could Have” category. It was a luxury purchase. It could not be advertised like a refrigerator or other white goods. It had to stand out as exclusive, limited, rare and high-quality, and offer a way for people to display their taste. Every print also needed to come with a story. People enjoy telling guests about the special things in their homes: why they chose them and the stories behind them. Those stories add to the pleasure of ownership.

I know this from personal experience as the client loves doing this very thing.

The client declined my initial suggestion to redesign the entire site around a curated collection of exclusive, rare, high-quality collectible prints.

I suggested that he use social media. He wanted me to manage it for him, but I could not commit the time required. So I offered to build a social media posting robot that would post on his behalf. He did not think it could be done, so I explained how it would work and what it would cost. He agreed, and I built the Media Bible project.

Meta's publishing setup proved difficult for me to configure. Meta provides APIs for automated publishing, but I could not obtain the permissions my project needed to publish directly. I therefore routed the posts through Publer, a third-party social media management service that connects to Meta through its APIs. The cloud robot creates posts by selecting an image from its library. It gives priority to significant dates in an artist's or band's biography. When no key date applies, it falls back to a carousel system aimed at audiophiles, general fans or people interested in unique decor. Each audience group has its own database of copy to pair with the selected image. At the time of writing, the Google Cloud running cost is about 47p a month.

<br><br>

![Publer overview showing 111 followers (+110), 335K reach and 6.72% engagement rate](assets/evidence/publer-overview-2026-11-05.png)

*Publer overview captured on 5 November 2026: 111 followers (+110), 335K reach and a 6.72% engagement rate.*

<br><br>

The robot began publishing in May 2026 and has posted as many as 18 times a day across Meta platforms, helping establish a brand identity. It has had no recorded failures. You can read about the process in [01 — Media Bible robot](01-media-bible-robot/README.md).

Although the robot was working, the website was still struggling to close sales. I repeated my view that the website was wrong for what he was offering. He disagreed again: it looked fine to him. Knowing him well enough to judge how likely he was to accept my proposal, I suggested a wager.

We agreed to spend £250, with a firm limit, on a campaign of 12 ads. I would create the ads, and he could review, edit, approve or reject them. We quickly agreed on the campaign content. He wanted to focus on PickArt's exclusive Beatles archive from December 1963. I agreed because, of all the posts my robot had made, the one featuring Paul McCartney had generated an order of magnitude more interaction than any other post.

We also agreed on how we would judge the result. If website traffic rose significantly but sales did not increase by a similar proportion, he would agree to a complete redesign. If traffic and sales rose in line with each other, I would refund the advertising costs. If traffic did not rise, I would cover the campaign costs. He agreed.

<br><br>

![Meta Ads Manager advanced preview showing the campaign image ads across placements](assets/evidence/meta-ads-manager-advanced-preview-2026-11-04.png)

*Meta Ads Manager’s advanced preview of the campaign’s image ads across placements.*

The Meta ad campaign was a success. You can read about the details in the relevant section. The firm that manages and hosts his website phoned him to ask what was going on because demand had risen so much. His sales, however, remained flat.

You can read about the Meta ad campaign here: [02 — Meta ad campaign](02-meta-ad-campaign/README.md)

The evidence was clear, so I kept the £250. That brings us to the complete website redesign I am now working on. To help the client see and experience the difference between the existing site and my proposal, I created a three-page mock-up demonstrating the core principles of my approach:

- **Exclusivity:** Present the prints as exclusive, unique, high-quality pieces with limited availability, far removed from the look of a white-goods site.
- **Beatles focus:** Give one page to PickArt's exclusive archive from the Beatles' December 1963 *Thank Your Lucky Stars* appearance. This section could expand to include the thousands of remarkable historical images the client has from across the show's history.
- **Framing gallery:** Let visitors view a chosen print in different frame and matting styles, then print a specification of their preferred option to take to a local framing artisan.

Together, these three pages turn my argument into something the owner can try out and experience. They show how the archive's rarity, the stories behind the photographs and the experience of choosing a print could work together to give visitors something they would value owning and talking about. The prototype provides a practical basis for feedback before the full shop is built.

The reasoning behind this three-page prototype is outlined in [03 — Website redesign](03-website-redesign/README.md).

| Phase | Question | Outcome and status |
| --- | --- | --- |
| [01 — Media Bible robot](01-media-bible-robot/README.md) | Could a system publish timely, audience-relevant music stories consistently? | Operational; 2,838 posts across Facebook and Instagram since regular publishing began in May 2026, with zero recorded failures as of 5 November 2026. |
| [02 — Meta ad campaign](02-meta-ad-campaign/README.md) | How would the existing shop respond to an exploratory paid campaign, and what could the journey reveal? | Completed experiment; it brought substantial traffic, while the owner reported little to no sales uplift. It informed the next phase. |
| [03 — Website redesign](03-website-redesign/README.md) | How might the shop better express the archive's stories and help visitors decide to buy? | A proposed experience is available as a mock-up; delivery and testing of the full redesign remain planned work. |

*The campaign tested the existing website, not the proposed redesign. The captured results cover 13 September–31 October 2026. Follow-up checks highlighted outdated or broken e-commerce components, informing the redesign phase's focus on maintainability.*

The robot's implementation remains private. This repository presents the public case study and selected evidence; it does not include private application code or operational data.

## Copyright and reuse

Copyright © 2026 TidyWeb. All rights reserved for TidyWeb's original case-study writing, editorial structure, and presentation. This repository is public, so GitHub users may view and fork it within GitHub under GitHub's Terms of Service. That does not grant a general licence to reuse TidyWeb material outside GitHub. Please get TidyWeb's written permission before copying, adapting, redistributing, publishing, or commercially using it.

PickArt's name and brand, archival photographs, print imagery, screenshots, and other third-party or platform material remain the property of their respective rights holders. This notice does not claim those materials or grant permission to reuse them. See [LICENSE](LICENSE).
