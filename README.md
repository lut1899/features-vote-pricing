# Cheap feature voting tool: what's the lowest paid entry, is there a free plan worth using, and which billing unit inflates the bill later? (All plans compared)

The lowest paid entry I could verify is **features.vote Lite at $9 a month**, or **$7.50 a month billed yearly** ($90 charged once), covering one project with a public board and a roadmap. There is **no free plan**, only a 14-day trial. If free is a hard requirement, the honest answer is that none of the fixed-price boards under $10 offer one, and the free tiers that do exist are capped in ways worth reading before you commit.

Cost also depends on the unit each vendor counts. A $9 board billed per project and a $15 board billed per seat can trade places within a year, so the tables below list the billing unit next to the price.

> **Quick pick:** one public board and a fixed bill, take features.vote Lite at $9/mo or $7.50/mo billed yearly. Several products, a changelog, private boards or your own domain, take Growth at $29/mo or $24.16/mo billed yearly. Neither has a free tier.
> 👉 [See the Lite and Growth plans on the features.vote pricing page](https://features.vote/pricing?via=productvotes)

## Every features.vote plan

| Plan | Per month | Billed yearly | What you get | Open |
| --- | --- | --- | --- | --- |
| **Lite** | $9 | **$7.50/mo** ($90/yr) | 1 project, public voting board, public roadmap, email notifications, moderation, basic customization | [ See Lite pricing](https://features.vote/pricing?via=productvotes) |
| **Growth** | $29 | **$24.16/mo** ($290/yr) | Unlimited projects, plus changelog, private boards, custom domain, analytics, comments, user segmentation, team management, no "Powered by" badge | [ See Growth pricing](https://features.vote/pricing?via=productvotes) |
| Free | — | — | Not offered. A 14-day trial without a credit card is the way in | [ Start the 14-day trial](https://features.vote/pricing?via=productvotes) |

The vendor's own line on scaling is "Pricing never scales with votes, voters or tracked users," and that holds on both tiers. What changes between Lite and Growth is project count and the features that close the feedback loop.

**The $9 tier stops earlier than most people expect.** Lite is the board and the roadmap. A changelog, private boards, a custom domain, analytics, user segmentation and removing the vendor badge all sit on Growth. A team that wants voters to see "shipped" needs the $29 plan, which is a 3.2x jump. Budget for Growth if a changelog or a branded domain is part of the plan; take Lite only if a single public board genuinely covers you.

## Cheap per what? The billing unit decides your second year

Prices below were checked against vendor pricing pages in October 2026. features.vote's figures were confirmed separately.

| Tool | Entry price (monthly / yearly) | What the bill counts | Free plan |
| --- | --- | --- | --- |
| WishKit | $15 / $12.50 | Flat, 2 projects at that price | Yes, 1 project, first 5 requests only |
| Canny | $99 / $79 | Tracked users | Yes, 25 tracked users, 5 admins |
| Featurebase | $37 per seat / $29 per seat | Seats | Yes, 1 seat and 1 board |
| Feature Upvote | $59 per board / $49 per board | Boards | No |
| Nolt | $39 / $29 | Boards | No |
| Upvoty | $15 / $13.50 | Projects (3 boards $39, unlimited $79) | No |
| Sleekplan | $15 / $13 | Plan tier | Yes, single admin, no roadmap |
| Frill | $25 / $22 | Plan tier, capped at 50 ideas | No |
| Fider | $25 hosted | Number of requests | Yes, self-hosted or up to 250 requests |
| FeedBear | $19 / $15 | Team members | No |
| UserJot | $29 | Plan tier | Yes, 2 boards, 3 admins |
| Looph | $19 Starter | Workspace plus tracked voters | Yes, 100 tracked voters |

Four of those units behave very differently once your product grows.

**Tracked users.** Canny counts anyone associated with feedback, and voters are feedback. The free tier covers 25. Pro starts at $99 a month ($79 billed yearly) for 100 tracked users and reaches $661 a month ($529 billed yearly) at 1,000. A board that succeeded at collecting votes is the thing that moves you up a tier.

**Seats.** Featurebase charges $37 per seat monthly, $29 yearly. A four-person team on Professional pays $300 a month billed monthly. Adding a support hire costs more than adding a thousand voters.

**Boards.** Feature Upvote runs $59 per board monthly, $49 billed yearly. Three boards, for example one per product line or language, is $177 a month. Nolt and Upvoty follow the same logic with lower ceilings.

**Flat, per project.** WishKit charges $15 for two projects and $39 for unlimited, with no counting of voters or seats. features.vote charges $9 for one project and $29 for unlimited projects. The catch on features.vote is the step at project two: Lite can't take it.

If you expect more than one board, price the tool at your two-year board count rather than today's. On per-board pricing, that number is the whole bill.

## What the free plans actually give you

Free tiers in this category are demos with a live URL, and the limits land where the product is most useful.

WishKit's free plan covers one project with unlimited users but **displays only the first five requests**, storing the rest until you upgrade. Canny's 25 tracked users run out after the first round of feedback from real customers. Featurebase gives one seat and one board, with no surveys or changelog. Sleekplan's free tier has a single admin and no roadmap. UserJot allows two boards and three admins. Fider is genuinely free if you self-host the open-source version, or free on the hosted plan up to 250 requests.

features.vote has no free plan at all, and that's a real disadvantage against WishKit, Canny, Featurebase, Sleekplan, UserJot and Fider. The trade is a 14-day trial with no card required, then $9. If your product isn't earning yet, $0 with a five-request cap beats a trial clock. If it is earning, $9 for an uncapped board is less than one Canny tier jump.

Worth noting: Looph's free plan includes 100 tracked voters, but visitors have to sign in with an email and password or a Google account before a vote counts. That's the next section.

## Does voting require an account?

features.vote markets **zero-signup voting**, and a visitor can vote without creating anything. That matters more than most feature lists, because a login step sits between a curious user and the vote you're trying to collect.

The rest of the field splits roughly in half. WishKit assigns a random device or browser ID, one vote per ID, with email optional. Feature Upvote takes one click, no account, no password, no email verification, and cleans duplicate votes by IP address. Looph states plainly that visitors sign in before voting, though the click is held and cast when they return. Upvoty is described by a competing vendor's comparison page as requiring an account before voting, so treat that one as unconfirmed.

For a small product the difference shows up in raw vote counts, not in the dashboard. If turnout is the point of building a board, put zero-signup near the top of your requirements.

features.vote also ships a native SwiftUI SDK with voting, roadmap and changelog views for iOS, iPadOS and macOS, which is unusual at this price. WishKit has an iOS SwiftUI SDK too, so it isn't unique, but a $9 board with an in-app option is a short list.

## Who should pay $9, who should pay $29, who should walk

Take Lite if you have one product, one public board, and a bill you don't want to recalculate as votes arrive. A two-person indie team shipping an iOS app is the clearest fit: fixed $9, SwiftUI SDK, no per-voter math, no free tier to outgrow.

Take Growth if you need a changelog voters can see, a private board for a B2B segment, or a board on your own domain. At $29 for unlimited projects, it undercuts Canny's entry tier by $70 a month billed monthly and Feature Upvote's second board by $30.

Walk away if a free plan is required, or if $9 needs to cover two projects. Lite holds one, and the second one is the upgrade trigger. 👉 [Check the current Lite price before your trial ends](https://features.vote/pricing?via=productvotes)

## FAQ

**What's the cheapest paid feature voting tool?**
features.vote Lite, at $9 a month or $7.50 billed yearly, is the lowest verified paid entry in this comparison. WishKit starts at $15, Upvoty and Sleekplan at $15, FeedBear at $19.

**Is there a free feature voting tool with unlimited voters?**
WishKit's free plan allows unlimited users but shows only five requests. Fider self-hosted is free and open source if you can run a server. features.vote offers a 14-day trial instead of a free tier.

**Can Lite run a second project?**
No. As of the October 2026 pricing check, Lite covers one project and a second requires Growth at $29.

**How much does yearly billing save?**
Lite drops from $9 to $7.50 a month, $108 down to $90 a year. Growth drops from $29 to $24.16, $348 down to $290 a year. Both are roughly 17%.

## The decision, in four lines

One public board and a fixed bill: features.vote Lite, $9 monthly or $90 a year. More than one product, or a changelog and custom domain: Growth, $29 monthly or $290 a year. Must be free: self-hosted Fider, or WishKit's capped free plan until you pass five requests. A $9 Lite board that needs a second project is a $29 Growth board, so count your projects before you start the trial.

Confirm the current price and trial terms on the pricing page before you enter payment details. 👉 [Compare the Lite and Growth plans](https://features.vote/pricing?via=productvotes)
