# Lean Analytics — Templates, Frameworks & Processes

---

## Part I: Foundation — What to Measure and Why

### What Makes a Good Metric

A metric is good only if it satisfies all four criteria:

| Criterion | Description |
|---|---|
| **Comparative** | Can be compared to other time periods, groups, or competitors |
| **Understandable** | People can remember and discuss it |
| **Ratio or rate** | More useful than raw counts; ratios relate two measures |
| **Changes behavior** | If acting on it doesn't change what you do, it's not a metric |

---

### Five Metric Type Pairs

| Pair | When to Use Each |
|---|---|
| **Qualitative vs. Quantitative** | Qualitative: unstructured, interviews, exploratory. Quantitative: structured, numbers, validation |
| **Vanity vs. Actionable** | Vanity: makes you feel good but doesn't drive decisions. Actionable: tied to something you control |
| **Exploratory vs. Reporting** | Exploratory: find new questions. Reporting: answer known questions |
| **Leading vs. Lagging** | Leading: predicts future behavior. Lagging: confirms past behavior |
| **Correlated vs. Causal** | Correlated: move together. Causal: one causes the other (more valuable; harder to prove) |

---

### Eight Vanity Metrics — Avoid These

These feel good but rarely drive decisions:

1. Hits
2. Page views
3. Visits
4. Unique visitors
5. Followers / friends / likes
6. Time on site / pages per visit
7. Emails collected
8. Downloads

**Why:** They are not ratios or rates, do not show context, and do not tell you whether users are actually engaged or converting.

---

### Actionable vs. Vanity Metric Examples

| Vanity | Actionable Replacement |
|---|---|
| Total registered users | Active users (used product in last 30 days) |
| Total page views | Engaged time on content pages |
| App downloads | App launch rate; % who pay |
| Email list size | Open rate; click-through rate |
| Social followers | Viral coefficient; sharing rate |

---

### The Lean Analytics Cycle

```
Find metric that matters most right now
        ↓
Design and run experiments
        ↓
Improve metric until it clears the line in the sand
        ↓
Move to the next stage / next metric
```

**Key principle:** You are looking for the metric that most accurately reflects the riskiest assumption in your business at this moment. That is the **One Metric That Matters (OMTM)**.

---

### One Metric That Matters (OMTM) — Four Reasons to Use It

1. Answers the most important question you have right now
2. Forces you to draw a line in the sand — a minimum threshold
3. Focuses the whole company on a single goal
4. Inspires a culture of experimentation to beat the target

**Rule:** The OMTM changes as you move through stages. Never have more than one OMTM at a time.

---

## Part II: Business Models

### Business Model Flipbook — Five Dimensions

Every business model can be described on five axes. Mix and match to explore possibilities:

| Dimension | Options |
|---|---|
| **Acquisition channel** | Viral, word of mouth, SEO, SEM, direct, social, app store, in-store |
| **Selling tactic** | Self-serve, inside sales, enterprise/field sales, marketplace |
| **Revenue source** | Subscription, transaction fee, advertising, licensing, freemium upsell, data |
| **Product type** | Software, media, user-generated content, marketplace, physical goods |
| **Delivery model** | SaaS, on-premise, mobile app, marketplace platform |

---

### Five Growth Knobs

Any business can grow by adjusting one or more of these levers:

1. **More stuff** — expand the product catalog or feature set
2. **More people** — acquire more customers
3. **More often** — increase purchase/use frequency
4. **More money** — increase revenue per customer (price, upsell, cross-sell)
5. **More efficiently** — reduce cost of delivery or acquisition

---

### Six Business Models — Key Metrics at a Glance

| Business Model | Primary Focus | OMTM Candidates |
|---|---|---|
| **E-commerce** | Repeat purchases, conversion | Purchase frequency; repurchase rate; shopping cart abandonment |
| **SaaS** | Churn, LTV, upsell | Monthly churn rate; MRR; CLV:CAC ratio |
| **Free Mobile App** | Engagement, in-app revenue | DAU/MAU; ARPDAU; % who pay |
| **Media Site** | Ad revenue, engagement | Engaged time; click-through rate; RPM |
| **User-Generated Content** | Content creation, engagement funnel | % who create content; spam rate; time on site per day |
| **Two-Sided Marketplace** | Liquidity, transaction volume | Buyer-to-seller ratio; sold-to-list ratio; GMV |

---

## Part III: Analytics Frameworks

### Pirate Metrics (AARRR) — Dave McClure

| Stage | What It Measures | Example Metrics |
|---|---|---|
| **Acquisition** | How users find you | CAC; paid vs. organic split; clicks; installs |
| **Activation** | First "aha" experience | First session length; onboarding completion; feature use on day 1 |
| **Retention** | Whether they come back | DAU/MAU; churn rate; session frequency; days since last visit |
| **Revenue** | Whether they pay | ARPU; ARPPU; conversion to paid; MRR |
| **Referral** | Whether they invite others | Viral coefficient; NPS; sharing rate; invitations sent |

---

### Engines of Growth — Eric Ries

| Engine | Core Dynamic | Key Metric |
|---|---|---|
| **Sticky** | High retention keeps growth compounding | Retention rate; churn rate; usage frequency |
| **Viral** | Users recruit other users | Viral coefficient (K); viral cycle time |
| **Paid** | Revenue funds more acquisition | CLV; CAC; time to customer breakeven |

**Viral coefficient formula:**
```
K = (invitations sent per user) × (invitation acceptance rate)

K > 1 = self-sustaining growth
K > 0.75 = meaningful viral component
K < 0.5 = supplemental channel only
```

---

### Lean Canvas — 9 Boxes and Their Metrics

| Canvas Box | What to Measure |
|---|---|
| **Problem** | % of interviewees who have the problem; % who know they have it |
| **Customer segments** | # of segments identified; which segment is early adopter |
| **Unique value proposition** | A/B test landing page conversion; response rate to pitch |
| **Solution** | MVP engagement rate; churn from MVP; willingness to pay |
| **Channels** | CAC by channel; conversion rate by channel; virality by channel |
| **Revenue streams** | Revenue per user; time to first payment; LTV by segment |
| **Cost structure** | Burn rate; cost per experiment; cost per customer |
| **Metrics** | OMTM; cohort retention; engagement milestones |
| **Unfair advantage** | Hard to copy (NPS, data moat, brand, ecosystem lock-in) |

---

### Problem-Solution Canvas (Weekly Document)

Two-page document updated weekly.

**Page 1 — Current State**

| Section | Contents |
|---|---|
| Current status | Key metrics snapshot (OMTM and supporting metrics) |
| Lessons learned | What experiments ran; what was learned; what changed |
| Top 3 problems | The three biggest blockers to hitting the next stage gate |

**Page 2 — Hypotheses and Tests**

| Problem | Hypothesized Solution | Metric to Track | Target |
|---|---|---|---|
| (describe problem) | (proposed change) | (what will move) | (line in the sand) |
| (describe problem) | (proposed change) | (what will move) | (line in the sand) |
| (describe problem) | (proposed change) | (what will move) | (line in the sand) |

---

### Three-Threes Model — Organizational Alignment

Designed to cascade focus from board level down to daily experiments:

| Level | Cadence | Focus |
|---|---|---|
| **Board** | Monthly | 3 big assumptions to validate this month |
| **Executive** | Weekly | 3 actions per assumption being tested this week |
| **Rank-and-file** | Daily | 3 experiments per action running today |

**How it works:** Each level owns a subset of the problem. The board defines what bets to make. Executives define how to test them. Teams run the actual experiments. Results flow back up.

---

### Bud Caddell Work Selection Framework — Three Rings

Use to decide whether to pursue a new opportunity or direction:

```
        [What you're good at]
               ↑
    ┌──────────┼──────────┐
    │          │          │
    │  Do it   │  Master  │
    │  for fun │  it and  │
[What you]    │  charge   │ [What you
 like ────────┼────────── can be
    │          │  paid for]
    │  Don't   │  Warn    │
    │  do it   │  others  │
    │          │          │
    └──────────┼──────────┘
               ↓
         [Neither good at
          nor paid for]
```

| Zone (Intersection) | Prescription |
|---|---|
| Like + Good at (not paid) | Do for fun / passion project |
| Good at + Paid (don't like) | Do, but plan exit |
| Like + Paid (not good at) | Learn fast or hire |
| All three | This is your calling — pursue it |

---

### Sean Ellis 40% Test — Product/Market Fit

**Method:** Survey active users with one question:
> "How would you feel if you could no longer use this product?"

| Response | Options |
|---|---|
| Very disappointed | Target response |
| Somewhat disappointed | |
| Not disappointed | |
| I no longer use it | |

**Threshold:** If 40%+ say "very disappointed," you have product/market fit.

**If below 40%:** Segment results. Find the sub-group with the highest "very disappointed" rate. That is your real target customer. Redesign for them.

---

### Growth Hacking Framework

1. Find a leading indicator metric that is early, measurable, and correlated to long-term retention
2. Correlate that metric to a business outcome (e.g., retention at 90 days)
3. Build predictions: "Users who do X within Y days retain at Z%"
4. Design UX changes to push more new users toward that leading indicator behavior

**Known leading indicators by company:**

| Company | Leading Indicator |
|---|---|
| Facebook | 7 friends in first 10 days |
| Dropbox | 1 file in 1 folder on 1 device |
| LinkedIn | Connections made in first N days |
| Twitter | Following a certain number of accounts early |

---

## Part IV: The Five Lean Analytics Stages

### Stage Gate Criteria — When to Advance

| Stage | Name | Core Question | Gate Criteria (Line in the Sand) |
|---|---|---|---|
| 1 | **Empathy** | Does the problem matter? | Confirmed that enough people have the problem, actively seek a solution, and will pay for it |
| 2 | **Stickiness** | Do users come back? | Retention is good enough to build on (varies by model) |
| 3 | **Virality** | Does it spread? | Viral coefficient > 0.75; users are actively recruiting others |
| 4 | **Revenue** | Can you make money? | CAC < 1/3 of CLV; LTV/CAC > 3x; positive unit economics |
| 5 | **Scale** | Can you grow efficiently? | Channel economics proven; operational costs declining per unit |

---

### Stage 1: Empathy — Customer Discovery

**Goal:** Confirm a real, painful problem with a reachable market.

**Qualitative first:** Use problem interviews. Do not show a solution yet.

**Problem Interview Scoring Rubric**

Score each interview out of 31+ possible points. A good interview scores 31 or above.

| Question | Scores |
|---|---|
| Interviewee ranked the problem as one of their top problems | 0–5 (not ranked to top ranked) |
| Interviewee is actively seeking a solution | 0–5 |
| Interviewee was engaged throughout the conversation | 0–5 |
| Interviewee agreed to a follow-up | 0–4 |
| Interviewee offered referrals to others with the problem | 0–4 |
| Interviewee offered to pay for a solution | 0–8 |

**Minimum target:** 31+ points; plan to conduct at least 15–20 interviews before drawing conclusions.

---

### Problem Interview — Question Flow

1. **Demographics / psychographics** — who is this person; what is their context
2. **World-view questions** — open-ended, about their life and work; no product mention
3. **Ranking question** — "Of these problems, which is most pressing?" (present list; watch their reaction)
4. **Exploration of current behavior** — "How do you deal with it today?"
5. **Willingness to pay** — "If something solved this perfectly, what would that be worth to you?"
6. **Referrals** — "Who else should I talk to?"

**Do not:** Pitch your solution. Validate demand for the problem only.

---

### Survey Design Process

1. Start with **demographic / psychographic** questions (who are they)
2. Ask **quantifiable questions** (scales, frequencies, rankings) before open-ended
3. End with **open-ended questions** (what would you change, what are you missing)
4. **Test on 3+ people** before sending broadly — fix confusing questions first
5. **Measure cost per completed response** — this is your survey CAC

**Answers-at-Scale Campaign** (for quantitative validation):
- Use Amazon Mechanical Turk or similar for fast, large-sample surveys
- Segment results by persona — find the cohort with the strongest signal
- Use to confirm or deny qualitative findings from interviews

---

### Stage 2: Stickiness — Building Something People Use

**Goal:** Build an MVP and prove users return and engage.

**Seven Questions Before Building Any Feature**

Before committing to a feature, answer all seven:

| # | Question |
|---|---|
| 1 | Why will this make things measurably better for users? |
| 2 | Can we measure whether it improved things? |
| 3 | How long will it take to build? |
| 4 | Will it overcomplicate the product for other users? |
| 5 | What is the risk if it doesn't work? |
| 6 | Is this innovation or optimization? |
| 7 | What do users themselves say they need? |

---

### Stage 3: Virality — Building Growth Mechanics

**Types of Virality**

| Type | Mechanism | Example |
|---|---|---|
| **Inherent virality** | Value increases with more users | Slack, WhatsApp |
| **Word-of-mouth virality** | Users tell friends unprompted | Great UX |
| **Incentivized virality** | Users invited by reward | Dropbox referral program |
| **Viral content** | Content spreads on its own | YouTube video, meme |
| **Artificial virality** | Paid installs, influencer seeding | Mobile game launches |

**Viral Coefficient Calculation**

```
Invitation rate = invitations sent per user per period
Acceptance rate = new signups ÷ invitations sent
Viral coefficient (K) = invitation rate × acceptance rate

Example:
- 100 users each send 5 invites = 500 invites
- 50 people accept = 10% acceptance rate
- K = 5 × 0.10 = 0.5

Target: K > 0.75 for meaningful viral; K > 1 for self-sustaining
```

**Viral Cycle Time:** The shorter, the better. Halving cycle time has more impact than doubling K.

---

### Stage 4: Revenue — Proving Unit Economics

**SaaS Magic Number**

```
Magic Number = (QRR[current] - QRR[prior]) × 4 ÷ QExpSM[prior]

Where:
- QRR = Quarterly Recurring Revenue
- QExpSM = Quarterly Sales & Marketing Expense

> 1.0 = Excellent; spend more on sales
0.75–1.0 = Acceptable
< 0.75 = Problem; fix retention or CAC before scaling
```

**CLV / CAC Ratio Targets**

| Ratio | Interpretation |
|---|---|
| < 3x | Business likely unsustainable |
| 3x | Minimum acceptable |
| 5–6x | Excellent; ready to scale |
| > 6x | Consider investing more in acquisition |

**Rule:** CAC should be less than 1/3 of CLV.

**Breakeven Types**

| Type | Definition |
|---|---|
| **Variable cost breakeven** | Revenue covers COGS for each unit sold |
| **Time to customer breakeven** | Time until a customer's revenue covers their CAC |
| **EBITDA breakeven** | Total revenue covers all operating expenses |
| **Hibernation breakeven** | Revenue needed to keep the company alive with no growth |

---

### Stage 5: Scale — Optimizing Growth

**Goal:** Replicate proven unit economics across larger channels without degrading efficiency.

**Signs you're ready to scale:**
- CAC is stable or declining across new customers
- Churn is below model-specific thresholds
- The sales/delivery process is documented and reproducible
- Support costs per customer are not rising

**Signs you're not ready:**
- CAC varies widely by cohort
- Churn is high among newer cohorts vs. early adopters
- Support tickets scale linearly with customers

---

## Part V: Model-Specific Metrics and Benchmarks

### Model + Stage Metrics Matrix

| Stage | E-commerce | SaaS | Free Mobile App | Media Site | UGC | Two-Sided Marketplace |
|---|---|---|---|---|---|---|
| **Empathy** | Problem/segment fit; survey demand | Problem/segment fit | App concept resonance; survey intent | Topic/audience demand | Content creation motivation | Supply-demand gap; pain of current solutions |
| **Stickiness** | 90-day repurchase rate; abandonment | Feature engagement; login frequency | DAU/MAU; session length; day-1 retention | Return visits; engaged time | Creation rate; return visits | Repeat transactions; buyer return rate |
| **Virality** | Referral rate; sharing; recommendation CTR | Referral invites; NPS | K-factor; share rate | Share-to-view ratio | UGC spread; content syndication | Seller/buyer referrals; word of mouth |
| **Revenue** | AOV; revenue/customer; margin | MRR; CLV; CAC; magic number | ARPU; ARPPU; % who pay | CPM; RPM; ad fill rate | Subscription conversion; donation rate | GMV; take rate; revenue/transaction |
| **Scale** | Repeat purchase rate; loyalty mode | Churn < 2%; upsell rate | Retention cohorts stable; ARPDAU growing | Audience growth; ad inventory | Spam rate low; engagement stable | Liquidity ratio; fraud rate; seller quality |

---

### E-commerce Model

**Operating Modes**

| Mode | Annual Repurchase Rate | 90-Day Repurchase Rate | Strategy Focus |
|---|---|---|---|
| **Acquisition** | < 40% | < 15% | Find new customers; top-of-funnel |
| **Hybrid** | 40–60% | 15–30% | Balance acquisition and loyalty |
| **Loyalty** | > 60% | > 30% | Maximize LTV; reduce churn |

**Key Metrics Checklist**

| Metric | What It Tells You |
|---|---|
| Conversion rate | % of visitors who buy |
| Purchases per year | Frequency of repurchase |
| Average shopping cart size | Revenue per transaction |
| Shopping cart abandonment | Where funnel breaks down |
| CAC by channel | Which acquisition channels pay |
| Revenue per customer | Effective LTV proxy |
| Keyword effectiveness | SEO/SEM performance |
| Recommendation acceptance rate | Cross-sell effectiveness |
| Virality / sharing rate | Word-of-mouth contribution |
| Mailing list CTR | Email channel health |
| Time to ship / stock availability | Operational performance |

**Conversion Rate Benchmarks by Vertical**

| Vertical | Typical Conversion Rate |
|---|---|
| Top retailers (Amazon, Netflix intent-based) | 15–40% |
| Catalog shopping | 5.8% |
| Software | 3.9% |
| Fashion | 2.3% |
| Average web retailer | 2–3% |
| Specialty | 1.7% |
| Electronics | 0.5% |
| Outdoor / sporting | 0.4% |

**Target:** Initial ~2%; 10% = excellent.

**Shopping Cart Abandonment Benchmarks**

| Benchmark | Rate |
|---|---|
| Average abandonment | ~65–66% |
| Free shipping day (Dec 2011) | 67.66% |
| Industry high estimates | 77% |

Top reasons for abandonment: high shipping costs (44%), not ready to purchase (41%), price too high (25%).

**WineExpress A/B Test Finding:** Free shipping offer consistently outperforms same net price with separate shipping charge (even when total cost is identical).

---

### SaaS Model

**Credit Card vs. No Credit Card at Signup**

| Metric | Credit Card Required | No Credit Card | No CC + Focus on Serious Users |
|---|---|---|---|
| Trial signup rate | 2% of visitors | 10% of visitors | 10% of visitors |
| Convert to paid | 50% of trials | 15% of trials | 25% of trials |
| Churn at first payment | Up to 40% | Up to 20% | ~20% |
| Net customers (from 5K visitors) | 30 (0.6%) | 60 (1.2%) | 100 (2.0%) |

**Recommendation:** No credit card wall + segment by usage (serious / casual / curious) + market to serious evaluators.

**Visitor Segments (Totango)**

| Segment | % of Visitors | Treatment |
|---|---|---|
| Serious evaluators | 20% | Priority sales focus |
| Casual evaluators | 20% | Nurture with content |
| Curious / bystanders | 60% | Do not invest heavily; encourage referrals |

**Freemium Decision Criteria**

Use freemium only when your product has:
- Low marginal cost per additional user
- Cheap or free marketing via product usage (inherent virality)
- Simple enough that no long evaluation or training is needed
- A "feels right if free" value proposition
- Increasing value the longer someone uses it
- A good viral coefficient

**Key SaaS Metrics**

| Metric | Definition | Target |
|---|---|---|
| Trial-to-paid conversion | % of trialists who become subscribers | 15–50% depending on model |
| Monthly churn | Subscribers lost ÷ subscribers at start of month | < 5% to prove business; < 2% to scale |
| Annual churn | Best-in-class | < 15% |
| CLV / CAC | Lifetime value ÷ cost to acquire | > 3x minimum; 5–6x excellent |
| Revenue growth per customer | YoY increase in revenue per existing customer | > 20% through upsell |
| Upsell rate | % of paying subscribers moving to higher tier per month | 2.3% is decent |
| Free-to-paid upgrade | % of free users upgrading per month | 0.6% is typical |

**Churn Formula**

```
Monthly churn rate = users lost this month ÷ users at start of month

Monthly churn of 2% = annual churn of ~22%
Monthly churn of 5% = annual churn of ~46%
```

**Negative Churn:** When expansion revenue (upsells, seat adds, cross-sells) exceeds lost revenue from churned customers. This is the goal state — it means the existing base grows revenue even without new customers.

---

### Free Mobile App Model

**Key Metrics Checklist**

| Metric | Benchmark |
|---|---|
| Downloads | Dependent on marketing/virality; no universal baseline |
| Initial app size | < 50 MB (iOS requires Wi-Fi above this; Android shows warning) |
| App launch rate (downloads → opens) | ~83% for engaged free apps; lower for casual free |
| Day-1 retention cliff | Up to 80% drop |
| 30-day retention | ~54% still active |
| 60-day retention | ~43% still active |
| 90-day retention | ~35% still active |
| % who pay (freemium) | ~2% |
| % who pay (in-app purchase game) | ~1.5% |
| ARPDAU — puzzle/sim/caretaking | $0.01–$0.05 |
| ARPDAU — hidden object/adventure/tournament | $0.03–$0.07 |
| ARPDAU — RPG/gambling/poker | $0.05–$0.10 |
| ARPDAU — good benchmark | > $0.05 minimum; $0.12–$0.15 for strong performers |
| ARPU (monthly) | ~$3/month per daily active player (~$0.10/day) |
| Ratings click-through — paid apps | < 1.5% |
| Ratings click-through — free apps | < 1% (often 0.07–0.73%) |

**CAC Benchmarks (Mobile)**

| Acquisition Type | Cost per Install |
|---|---|
| Mercenary / paid installs (low quality) | $0.10–$0.70 |
| In-app ad (legitimate) | $1.50–$4.00 |
| Target blended average | $0.50–$0.75 |

**Rule:** Never spend CLV on installs — platform/app store tax is 30%, plus income tax, so $1 revenue = ~$0.60 net.

**Mobile App Loyalty Matrix**

| Usage Frequency | Retention | Revenue Strategy |
|---|---|---|
| High / loyal | High 90-day retention | Advertising, recurring fees, in-app content |
| High / transient | Low 90-day retention (need completed) | Per-transaction fee; re-contact rights |
| Low / loyal | Infrequent but return | Upsell, virality, keep in "utility belt" |
| Low / disloyal | Neither | One-time purchase or upfront fee |

**Mobile User Spending Segments (Whales / Dolphins / Minnows)**

| Segment | % of Payers | ARPPU | Strategy |
|---|---|---|---|
| Whales | 10% | ~$20+ | Upgrades, premium content, exclusivity |
| Dolphins | 40% | ~$5 | Recurring small content purchases |
| Minnows | 50% | ~$1 | Convert from free; low-friction first purchase |

---

### Media Site Model

**Key Metrics**

| Metric | Benchmark |
|---|---|
| Ad click-through rate (typical) | 0.5–2% |
| Ad CTR (minimum) | > 0.08% (blank ad baseline from ARF) |
| Paid search CTR | ~2% globally; Bing 2.8%, Google 2.5%, Yahoo 1.4% |
| Engaged time — landing page (media) | 47 seconds average |
| Engaged time — content page (media) | 90 seconds average |
| **Target for content pages** | > 90 seconds |
| Sessions-to-clicks ratio | Expect to lose ~5% of clicks before visitor arrives |

**Engaged Time by Page Type**

| Site Type | Landing Page | Non-Landing Page |
|---|---|---|
| Media | 47 sec | 90 sec |
| General average | 61 sec | 76 sec |
| SaaS | Low (task completion) | Low (productivity) |

**Sharing Behavior**

| Platform | Median Views per Share |
|---|---|
| Facebook | 9 views per share |
| Twitter | 5 views per share |
| Reddit (front page effect) | 36 views per share |

**Finding:** Most sharing is intimate (among close friends), not broadcast. Don't assume a viral spike from a few influencers — the groundswell comes from many small shares.

**Revenue Formulas**

```
Sponsorship revenue = # of targeted visitors × sponsorship rate

Display ad revenue = # of impressions × CPM ÷ 1,000

Click-through revenue = # of impressions × CTR × CPC

Affiliate revenue = # of clicks × conversion rate × avg order value × commission %
```

**Referral Quality Comparison**

| Source | Avg Peak Concurrent Users | Total Engaged Time (2 weeks) |
|---|---|---|
| Editorial referral (tech/politics site) | 70 | 9,510 minutes |
| Facebook referral | 51 | 2,670 minutes |
| Twitter referral | 28 | 917 minutes |

Social referrals spike short and drop fast. Editorial referrals generate sustained, higher-quality engagement.

---

### User-Generated Content Model

**UGC Engagement Funnel**

| Level | User Type | % of Total Visitors |
|---|---|---|
| 1 | Lurkers | ~25% |
| 2 | Easy engagers (like, vote, share — central to product) | 60–70% |
| 3 | Content creators / active contributors | 5–15% |
| 4 | Heavy contributors (hyperactive core) | ~1% of users; generate ~80% of content |

**Participation inequality benchmarks:**

| Platform | Lurkers | Occasional | Frequent |
|---|---|---|---|
| Blogs | 95% | 5% | 0.1% |
| Wikipedia | 99.8% | 0.2% | 0.003% |
| Amazon reviews | 99% | 1% | tiny |

**Engagement by Activity Type (Global Web Index)**

| Activity | Global Average |
|---|---|
| Watching (video, blogs, forums) | ~78% |
| Sharing (updates, photos) | ~55% |
| Commenting (on news, blogs, retail) | ~38% |
| Producing (blog, video, news story) | ~30% |

*Note: China outperforms all others on production (59%); Japan and France underperform.*

**Key UGC Metrics**

| Metric | Target / Benchmark |
|---|---|
| Time on site per day | ~17 minutes = good stickiness |
| % creating content | Monitor cohort trend; optimize funnel |
| Spam rate | At scale, spam can reach 50% of submissions; build filters early |
| Flagging quality | Track which users flag accurately; spam often flags non-spam |

---

### Two-Sided Marketplace Model

**Key Tracking Tables**

**Table 1: Site Activity**

| Metric | What It Reveals |
|---|---|
| Site visitors | Top-of-funnel health |
| Buyers visiting | Demand side health |
| Engaged buyers (browse + search) | Purchase intent |
| Sellers / total listings | Supply side health |
| Active sellers / active listings | Real supply (not zombie listings) |
| Sales volume | Transaction velocity |
| Customer satisfaction (NPS or rating) | Quality of experience |
| Revenue / GMV | Business health |

**Table 2: Supply Quality**

| Metric | What It Reveals |
|---|---|
| Quality of listings (photo, description, price) | Seller enablement |
| Searches without results | Demand not met by supply |
| Flagged / removed listings | Fraud and quality control |
| Sold-to-list ratio | Inventory liquidity |
| Buyer-to-seller ratio | Market balance |

**Top 10 Analysis for Marketplaces**

Run regularly:
- Top 10 buyers by revenue
- Top 10 sellers by volume
- Top 10 product categories by revenue
- Peak price ranges, times of day, days of week

**Marketplace Chicken-and-Egg Strategy**

Etsy solved it by making buyers and sellers the same people at launch (craft makers who also bought craft supplies). To replicate:
- Identify users who are both supply and demand
- Build for one side first (supply is usually harder to get)
- Use curation, exclusivity, or white-glove seller onboarding to establish quality supply before driving buyer demand

---

## Part VI: Global Benchmarks

### Cross-Model Lines in the Sand

| Metric | Good | Exceptional | Problem |
|---|---|---|---|
| Weekly growth rate | 5–7% | 10%+ | ~1% (not found fit yet) |
| Monthly active users | 30% of registered | — | < 10% |
| Daily active users | 10% of registered | — | < 2% |
| Max concurrent users | 10% of DAU | — | — |
| CAC vs. CLV | CAC < 1/3 of CLV | — | CAC > CLV |
| Viral coefficient | > 0.75 | > 1.0 (self-sustaining) | < 0.5 |
| Email open rate | 20–30% | — | < 15% |
| Email CTR | > 5% | — | < 2% |
| Uptime (paid services) | > 99.5% | 99.9%+ | < 99% |
| Avg engaged time on page | ~1 minute | — | < 30 sec |
| Page load time | < 5 sec | < 2 sec | > 10 sec (significant drop-off) |
| Churn (SaaS) | < 5%/month | < 2%/month | > 5%/month |
| 90-day mobile app retention | 35%+ | 50%+ | < 20% |
| UGC time on site/day | 17 min | — | < 5 min |
| Media engaged time (content) | 90 sec | — | < 47 sec |

**Page load note:** > 10 seconds = significant drop-off; > 15–18 seconds = near-zero engagement.

---

### SaaS-Specific Benchmarks

| Metric | Threshold |
|---|---|
| Monthly churn (minimum viable) | < 5% |
| Monthly churn (ready to scale) | < 2% |
| Annual churn (best-in-class) | < 15% |
| Revenue growth per existing customer | > 20% YoY |
| CLV / CAC | > 3x; 5–6x = excellent |
| SaaS Magic Number | > 1 = grow sales spend; < 0.75 = fix before spending |
| Freemium upgrade rate (month 1) | < 1% |
| Freemium upgrade rate (after 2 years) | Up to 12% (Evernote) |
| Upsell rate (tier upgrade per month) | 2.3% |
| Free-to-paid upgrade per month | 0.6% |

---

### Mobile-Specific Benchmarks

| Metric | Threshold |
|---|---|
| App size (download via cellular) | < 50 MB |
| Day-1 retention loss | Up to 80% |
| 30-day retention | ~54% |
| 90-day retention | ~35% |
| % who pay (freemium) | ~2% |
| % who pay (in-app purchase) | ~1.5% |
| ARPDAU minimum | > $0.05 |
| Blended CAC target | $0.50–$0.75 |

---

## Part VII: Analytical Techniques

### Cohort Analysis

**Purpose:** Track how groups of users (cohorts) who started at the same time behave over time. Eliminates the distortion of mixing old and new users in a single aggregate number.

**Standard cohort table structure:**

| Cohort (month joined) | Month 0 | Month 1 | Month 2 | Month 3 |
|---|---|---|---|---|
| January | 100% | 60% | 42% | 31% |
| February | 100% | 58% | 40% | — |
| March | 100% | 62% | — | — |

**What to look for:**
- Each cohort should retain better than the prior one (improving product)
- If later cohorts retain less well, something is wrong with acquisition or activation
- Use to measure the true impact of a product change: before vs. after cohorts

**UGC Engagement Funnel by Cohort**

| Cohort | % Creating | % Commenting | % Voting |
|---|---|---|---|
| Month 1 | x% | y% | z% |
| Month 2 | x% | y% | z% |

Track month-over-month change in each conversion rate. Improving rates confirm feature efficacy.

---

### A/B Testing

**When to use:** You have a clear hypothesis, a measurable outcome, and enough traffic for statistical significance.

**Process:**
1. Define a single hypothesis (e.g., "removing the credit card field will increase trial signups")
2. Pick a single metric to measure
3. Split traffic randomly between A (control) and B (variant)
4. Run until statistical significance is achieved — do not stop early
5. Implement the winner; design the next test

**Anti-patterns:**
- Testing too many variables simultaneously (use multivariate instead)
- Stopping when you see a result you like (peeking)
- Testing without a clear hypothesis
- Declaring victory with too little traffic

---

### Segmentation

**Purpose:** Disaggregate aggregate data to find which sub-groups behave differently.

**Common segmentation axes:**

| Axis | Why It Matters |
|---|---|
| Acquisition channel | Different channels bring different quality users |
| Cohort (join date) | Product improvements affect later cohorts differently |
| Geography | Culture, language, pricing affect behavior |
| Device type | Mobile vs. desktop users have different needs |
| Paying vs. free | Reveals value drivers |
| User tier (whale / dolphin / minnow) | Drives pricing and engagement strategies |
| Enterprise customer size | Big customers ≠ best customers |

---

### When to Use Each Analytical Technique

| Technique | Use When |
|---|---|
| **Cohort analysis** | Tracking behavior over time for groups with the same start condition |
| **A/B testing** | Testing a single change with a clear hypothesis |
| **Multivariate testing** | Testing combinations of changes simultaneously |
| **Funnel analysis** | Understanding where users drop out of a sequence |
| **Segmentation** | Aggregate data is misleading; need to find the "who" |
| **Surveys** | Quantifying what users think or intend |
| **Problem interviews** | Understanding the problem space before building |
| **Solution interviews** | Validating whether your proposed solution resonates |
| **Engagement metrics** | Measuring stickiness and activation |

---

## Part VIII: Enterprise Startups

### B2C vs. B2B Customer Development

| Dimension | B2C | B2B |
|---|---|---|
| Sample size | Polling (statistical sample) | Census (talk to every prospect) |
| Feedback collection | Mass surveys, analytics, A/B tests | Direct calls, meetings, discovery workshops |
| Buyer ≠ user? | Usually the same | Often different (purchasing vs. line of business) |
| Cycle time | Days to weeks | Months to years |
| Iteration speed | Fast | Slow (customer changes slowly) |
| Test methodology | Statistical significance | Qualitative depth; reference selling |

---

### Enterprise Startup Lifecycle — Lean Analytics Stages

| Stage | Enterprise Focus | Key Risk | Key Metric |
|---|---|---|---|
| **Empathy** | Consulting and segmentation; talk to every prospect | Building for one customer, not a market | Ease of getting meetings; % of prospects with shared need |
| **Stickiness** | Standardize product; manage integration costs | Won't integrate; requires too much customization | Integration cost per customer; usability (Zero Overhead Principle) |
| **Virality** | Referrals, word of mouth, case studies | Slow word-of-mouth cycle | # of reference customers willing to take calls |
| **Revenue** | Direct sales; support costs; cash flow | High cost-to-serve; unscalable CAC | Support cost per customer; churn; operating margin |
| **Scale** | Channel sales; ecosystem (APIs, partners) | Channel won't sell without you | # of channel-closed deals; API usage per customer |

**Time to scale (enterprise):** 5–10 years to established, validated channels.

---

### Enterprise Customer Segmentation (A/B/C Framework — Zach Nies)

| Segment | Characteristics | Treatment |
|---|---|---|
| **A customers** | Large, negotiated heavy discounts, high demands | Limit time investment; don't let them set the roadmap |
| **B customers** | Low maintenance, see themselves as partners, give useful insight | Prioritize; bring more of these on |
| **C customers** | Demanding, disruptive, want things that hurt the business | Re-price to profitability or encourage them to leave |

**Rule:** Top 20% of customers often generate 150–300% of profits. Bottom 10% can destroy 50–200% of profits.

---

### Enterprise Metrics Unique to B2B

| Metric | What It Tells You |
|---|---|
| Ease of getting meetings | Proxy for later sales difficulty |
| Lead volume and bookings | Revenue pipeline before product launches |
| Conversion rate by funnel stage | Whether the sales process is repeatable |
| Integration cost per customer | Whether product is truly standardized |
| % of revenue from top 1–3 customers | Concentration risk; disentanglement need |
| Support ticket volume per customer | True cost-to-serve |
| API usage per customer | Depth of lock-in; switching cost |
| # of reference customers | Readiness for channel sales |

**Zero Overhead Principle (DJ Patil):** No feature may add training costs to the user. Simplicity is the price of entry for enterprise disruptors.

---

## Part IX: Intrapreneurs

### Kelly's 14 Rules — Adapted for Lean Intrapreneurs

1. Get executive buy-in before starting; make sure others know you have it
2. Insist on access to real customers, not just internal proxies
3. Build a small, agile, action-oriented team — if you can't, you don't have real buy-in
4. Use on-demand, rented technology (cloud, opex over capex) to enable rapid change
5. Minimize meetings; keep reporting simple and consistent; document progress for later analysis
6. Keep data current; don't hide results from the organization; consider full cost of innovation
7. Use better suppliers when available; leverage host organization's scale where it helps
8. Streamline testing; build on reliable building blocks; don't reinvent wheels
9. Use the product yourself; get face-time with end users; don't delegate testing
10. Agree on goals and success criteria before starting — this is your prenuptial agreement
11. Secure access to funds without excessive paperwork or re-selling people mid-project
12. Get daily interaction with customers or close proxies (support, post-sales)
13. Limit outside access to the team; don't leak half-finished ideas before they're tested
14. Reward performance on results; break normal compensation models to retain entrepreneurial talent

---

### Intrapreneur Stage Model

| Stage | Focus | Key Action |
|---|---|---|
| **Step 0: Buy-in** | Executive sponsorship | Define goals, resources, rules, metrics before starting |
| **Empathy** | Find problems; don't test demand | Interview customers and competitors' customers |
| **Stickiness** | Build real MVP | Factor in host company constraints (compliance, integration) |
| **Virality** | Add growth mechanics | Every product needs an interactive/viral element |
| **Revenue** | Price within ecosystem | Account for channel conflicts and cannibalization |
| **Scale / Handoff** | Transfer to mainstream org | Transition gracefully; find next disruption |

---

### BCG Box — Product Portfolio and Innovation Focus

| | **High Market Share** | **Low Market Share** |
|---|---|---|
| **High Growth** | Star: invest to maintain growth | Question mark: invest to build share |
| **Low Growth** | Cash cow: harvest, reduce cost | Dog: sell or reinvent |

**For intrapreneurs:**
- **Question marks:** Empathy stage; focus on finding product/market fit
- **Cash cows:** Scale stage; optimize margins; defend from disruption
- **Stars with stalling growth:** Add viral/mobile elements; seek new markets
- **Dogs:** Return to Empathy; reframe the problem entirely

---

## Part X: Building a Data Culture

### Six Steps to Instill Analytics in Any Organization

1. **Start small** — pick one meaningful, non-political metric and show improvement
2. **Set clear goals** — define the line in the sand before starting; align everyone on success criteria
3. **Get executive buy-in** — especially critical if pushing analytics upward through the company
4. **Make it simple** — use the OMTM; a good metric is one that's easy to understand at a glance
5. **Ensure transparency** — share data and methodology; destroy data silos
6. **Don't eliminate gut** — use analytics to prove gut right or wrong, not to replace judgment entirely

---

### Six Habits of Unrealistic Leaders (Bossidy & Charan) — Anti-Patterns

| Habit | Counter-behavior |
|---|---|
| Filtered information | Demand raw data; talk to customers directly |
| Selective hearing | Track metrics that challenge your assumptions, not confirm them |
| Wishful thinking | Draw a line in the sand; if you miss it, acknowledge it |
| Fear | Make experimentation safe; reward learning from failures |
| Emotional over-investment | Use the OMTM to depersonalize decisions |
| Unrealistic expectations from capital markets | Set internal benchmarks before external ones |

---

### "Not This / This" — Metric Quality Examples

| Not This (Vanity) | This (Actionable) |
|---|---|
| Total registered users | Users active in last 30 days |
| Total page views | Engaged time per session |
| App downloads | % who launched within 24 hours |
| Email list size | Open rate + CTR |
| Social followers | Viral coefficient |
| Revenue this month | Revenue per customer (LTV trend) |
| Feature requests submitted | Features that improved the OMTM |

---

### Common Anti-Patterns and Why They Fail

| Anti-Pattern | Why It's a Problem |
|---|---|
| Tracking too many metrics | No clear focus; metric moves without knowing which change caused it |
| Moving the line in the sand to match ability | You're optimizing toward local maximum, not product/market fit |
| Optimizing a vanity metric | Can improve while business deteriorates |
| A/B testing without statistical significance | Decisions based on noise, not signal |
| Skipping cohort analysis | Aggregate numbers hide deteriorating retention |
| Not segmenting by acquisition channel | Different channels bring different quality users; blending hides CAC problems |
| Confusing correlation with causation | Correlated leading indicator ≠ something you should optimize for directly |
| Using survey data without validation | People say what they think they want; actions reveal actual preferences |
| Building features without measuring impact | No feedback loop; can't know if change helped |
| Treating all churn the same | Churn from bad-fit customers vs. good-fit customers is very different |

---

### Key Terminology Reference

| Term | Definition |
|---|---|
| **OMTM** | One Metric That Matters — the single metric most critical to your current stage |
| **Line in the sand** | A minimum threshold for an OMTM; if you clear it, move to next stage |
| **Cohort** | A group of users who share the same start date or experience |
| **Pirate Metrics / AARRR** | Acquisition, Activation, Retention, Revenue, Referral |
| **Viral coefficient (K)** | K = invitation rate × acceptance rate; K > 1 = self-sustaining growth |
| **Viral cycle time** | Time from when a user invites someone to when that someone becomes active |
| **Negative churn** | When expansion revenue from existing customers exceeds revenue lost to churn |
| **CLV / LTV** | Customer Lifetime Value — total revenue expected from a customer over their life |
| **CAC** | Customer Acquisition Cost — total spend to acquire one customer |
| **SaaS Magic Number** | (QRR growth × 4) ÷ prior quarter S&M expense; > 1 = scale S&M spend |
| **Product/market fit** | > 40% of active users say they'd be "very disappointed" to lose the product |
| **Empathy stage** | First stage; validate that the problem is real and users would pay for a solution |
| **Stickiness stage** | Second stage; prove users return and engage with the MVP |
| **Zero Overhead Principle** | No feature may add training costs to the user (enterprise disruption rule) |
| **ARPU** | Average Revenue Per User |
| **ARPPU** | Average Revenue Per Paying User |
| **ARPDAU** | Average Revenue Per Daily Active User |
| **DAU / MAU** | Daily Active Users / Monthly Active Users — ratio reveals engagement intensity |
| **GMV** | Gross Merchandise Value — total transaction value through a marketplace |
| **Take rate** | % of GMV captured as revenue by the marketplace |
| **CPM** | Cost Per Mille — revenue per 1,000 ad impressions |
| **RPM** | Revenue Per Mille — revenue earned per 1,000 page views |
| **Freemium** | Free base product + paid upgrade; works best with low marginal cost and viral coefficient |
| **Skunk Works** | Autonomous internal team shielded from corporate inertia, charged with innovation |
| **BCG Box** | 2×2 matrix: stars (high growth/share), cash cows (low growth/high share), question marks (high growth/low share), dogs (both low) |
| **Bass diffusion curve** | S-curve model of product adoption across a market |
| **Discrete choice** | Binary or limited-choice selection; more predictive than Likert scales in user research |
| **Three-Threes Model** | Board → 3 assumptions; execs → 3 actions per assumption; teams → 3 experiments per action |
| **Problem-Solution Canvas** | Two-page weekly document tracking current metrics, lessons, top problems, and hypothesized solutions |
