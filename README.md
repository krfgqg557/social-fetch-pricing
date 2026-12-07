# Social Fetch plans: what each tier costs, do credit packs ever beat a subscription, and which plan fits your volume? (full price tables)

Social Fetch sells credits two ways, and the two ways don't convert at the same rate. The Starter plan costs $29 a month for 18,000 credits. The headline rate of **$1.35 per 1,000 credits** belongs to the Scale annual plan, and getting it means paying **$2,430** up front for 1,800,000 credits a year.

Below are both price tables in full, the four billing rules that decide what you actually pay, what the free credits cover, and a short rule for matching a tier to your monthly volume.

> **Quick answer.** One user, under 18,000 credits a month: Starter at $29. Several people logging in: Growth at $79, which includes 5 seats. Steady volume near 150,000 credits a month: Scale annual at $2,430. A one-off project with no ongoing commitment: a credit pack, since pack credits never expire.
> 👉 [See every Social Fetch plan and credit pack side by side](https://socialfetch.dev/r/cash20)

## Social Fetch plans and prices

The three subscription tiers differ in credits per month, seats, and price. Included credits reset each billing period, and the workspace shares one balance and one bill.

| Plan | Credits per month | Monthly | Annual | Per 1,000 credits (monthly) | Get started |
| --- | --- | --- | --- | --- | --- |
| Starter | 18,000 | $29 | $310 | $1.61 | [ Starter plan](https://socialfetch.dev/r/cash20) |
| Growth | 50,000 | $79 | $850 | $1.58 | [ Growth plan](https://socialfetch.dev/r/cash20) |
| Scale | 150,000 | $225 | $2,430 | $1.50 | [ Scale plan](https://socialfetch.dev/r/cash20) |

Two details sit outside the table. Seats are 1 on Starter, 5 on Growth and 25 on Scale, and only Growth and Scale can add more at $5 per seat per month. For anything at 1M+ credits, invoicing, or custom terms, Social Fetch points to Enterprise and doesn't publish a price.

## Credit packs: one-time purchases that never expire

Packs are the pay-as-you-go side. You buy credits once, they sit in the balance until you spend them, and they don't reset.

| Pack | Credits | Price | Per 1,000 credits | Buy |
| --- | --- | --- | --- | --- |
| Starter pack | 1,000 | $14 | $14.00 | [ 1,000-credit pack](https://socialfetch.dev/r/cash20) |
| Project pack | 5,000 | $29 | $5.80 | [ 5,000-credit pack](https://socialfetch.dev/r/cash20) |
| Growth pack | 25,000 | $59 | $2.36 | [ 25,000-credit pack](https://socialfetch.dev/r/cash20) |
| Scale pack | 230,000 | $379 | $1.64 | [ 230,000-credit pack](https://socialfetch.dev/r/cash20) |

## Do credit packs ever beat a subscription?

Sometimes, but the window is narrower than the packaging suggests. The $29 price point exists on both sides of the page and buys very different amounts.

Spend $29 on the Project pack and you get 5,000 credits, once, at **$5.80 per 1,000**. Spend $29 on Starter monthly and you get 18,000 credits this month, and another 18,000 next month, at $1.61 per 1,000. For anyone with recurring needs, the subscription is roughly three and a half times the credits at the same price.

The volume argument doesn't rescue packs either. The biggest pack, 230,000 credits for $379, works out to **$1.64 per 1,000**, which is more expensive than Starter monthly ($1.61) and more expensive than every annual tier. And the smallest pack, 1,000 credits for $14, is the worst rate on the entire page at $14 per 1,000. Pack pricing improves with size but never catches up to subscription pricing.

What packs actually offer is a single feature subscriptions don't have: credits that never expire, bought once with no recurring charge. That matters if you're running a migration, backfilling historical posts for a launch, or testing an idea you might abandon next month. It also works as a manual top-up when a busy month outruns your plan without pushing you into the next tier. For continuous production volume, packs are the expensive way to buy the same credits.

## Four rules that change your real bill

### 1. Failed lookups still cost credits

A lookup that comes back with `lookupStatus` of `not_found`, `private`, or `restricted` is billed like any other call. Social Fetch states this plainly: it's a 200 response, not an error. Only `GET /v1/whoami` and `GET /v1/balance` are free.

The practical consequence is that your cost per usable record runs above the list rate whenever you're querying handles that may not exist, private accounts, or restricted content. If a third of your queries miss, you're paying for those misses out of the same balance. Budget for the misses rather than treating them as free retries.

### 2. Rollover is asymmetric

Monthly plans reset to zero each period. Annual plans carry unused credits into the next month, capped at one month's allowance. So annual billing isn't purely a discount; it also absorbs a quiet month. If your usage swings, that cap is worth more than it looks.

### 3. Seats are bundled, then charged per head

Starter is a single seat. Growth includes 5 and Scale includes 25, with additional seats at **$5 per month each**. A five-person team on Growth pays nothing extra; a sixth person adds $60 a year.

### 4. An empty balance returns a 402

When credits run out, metered routes return `402 insufficient_credits` rather than serving the request. Auto-refill can buy a prepaid refill pack automatically when your balance drops, which keeps a pipeline running but also means spend can continue without a manual step. Set it deliberately.

👉 [Open an account and check exact per-endpoint credit costs before you commit](https://socialfetch.dev/r/cash20)

## How much does annual billing actually save?

Three numbers, straight from the monthly and annual prices:

- Starter: $310 a year instead of $348, a saving of **$38**
- Growth: $850 instead of $948, a saving of **$98**
- Scale: $2,430 instead of $2,700, a saving of **$270**

Convert those annual prices back into unit rates and you get about $1.44 per 1,000 credits on Starter and $1.42 on Growth. Both figures are arithmetic on the published prices and credits. The $1.35 rate on Scale is the one Social Fetch states itself, because $2,430 for 1,800,000 credits divides exactly.

The percentage saving is modest, roughly 11% to 12% at every tier. What makes annual worth considering is the combination of that discount with rollover, not the discount alone.

👉 [Compare the monthly and annual prices on the official pricing page](https://socialfetch.dev/r/cash20)

## The free credits, and what they're for

New accounts get 100 credits on signup with no card required, plus 250 more if you save a card, and nothing is charged when you do. That's 350 credits total, once.

Social Fetch calls this "free to start" rather than a free plan, and the distinction is real: there is no permanent free tier, and the allowance doesn't renew. It's enough to fire real requests against real endpoints and see how many credits each one consumes. That matters here, because credit costs vary by endpoint, they're listed on each endpoint's documentation page and in the machine-readable endpoint index, and every response reports what it charged in `meta.creditsCharged`. You can measure your own cost per query before paying anything.

What 350 credits translates into in query volume depends entirely on which endpoints you call, so treat the free allowance as a measuring tool rather than a trial period with a fixed length.

👉 [Start with the 100 free credits, no card needed](https://socialfetch.dev/r/cash20)

## Which plan fits your situation

- **Evaluating the API:** use the free credits, watch `meta.creditsCharged`, then decide. No subscription needed to test.
- **Solo developer with steady but small volume:** Starter at $29 monthly. Move to $310 annual once you know you'll stay a year.
- **Small team, several logins:** Growth at $79. Five seats included, and the per-credit rate edges below Starter.
- **Product or internal tooling at scale:** Scale. At $225 monthly the rate is $1.50 per 1,000, and the annual version is the cheapest credit on the page.
- **One-off project or unpredictable spikes:** a credit pack, sized to the job. Nothing expires if the project slips.
- **1M+ credits, procurement, invoicing:** Enterprise. Price isn't public, so this is a conversation rather than a checkout.

## Where Social Fetch is a poor fit

There's no contractual SLA. Uptime is published on a public reliability page, and that's the commitment you get; if you need a signed service-level agreement with remedies, this isn't the vendor for that.

It's a social platform data API, not a general-purpose web scraper. If your targets are ordinary websites rather than social profiles, posts, comments and search results, you're shopping in the wrong category.

There's also no permanent free plan, and pricing is per endpoint rather than per request, which means forecasting a bill requires reading the credit cost for each route you plan to call. Teams that want a single flat number per month will find that annoying.

One warning on price research: some third-party comparison sites still list Starter as 10,000 credits at $2.50 per 1,000. The official page says 18,000 at $1.61. If a number you saw elsewhere doesn't match the tables above, the tables above are the ones to trust.

## FAQ

**Do credits expire?** Pack credits never expire. Monthly plan credits don't roll over. Annual plan credits roll over up to one month's allowance.

**Am I charged for a query that finds nothing?** Yes. `not_found`, `private` and `restricted` are billed as normal 200 responses.

**Can I add people to my plan?** Starter is one seat. Growth includes 5 and Scale includes 25, with extra seats at $5 per month each.

**Is there a free plan?** No permanent one. There are 100 credits at signup plus 250 for saving a card, granted once.

**What happens when the balance hits zero?** Metered requests return `402 insufficient_credits` until you top up or Auto-refill purchases a pack.

## Before you check out

Pick by volume first, then by billing cycle. Under 18,000 credits a month with one user, Starter monthly is the low-risk entry, and $310 annual is the same plan with a $38 discount plus rollover. Multiple logins push you to Growth at $79, where the 5 included seats usually cover the difference on their own. Only go to Scale if you're genuinely near 150,000 credits a month, because $2,430 is a real commitment and the annual rate is where the **$1.35 per 1,000** headline lives.

Two things to confirm before paying: read the credit cost on each endpoint you intend to call, since that's the number your bill is built from, and decide whether Auto-refill should be on. It keeps pipelines alive and it also spends without asking.

👉 [Choose the Social Fetch plan that matches your monthly credit volume](https://socialfetch.dev/r/cash20)
