# Will You Accept That Coupon?

## What's This About?

Picture this: you're driving around town when suddenly your phone buzzes with a coupon for a nearby bar or coffee shop. Do you take the detour? Use it later? Ignore it completely?

This project digs into exactly that question using real survey data from Amazon Mechanical Turk. I analyzed over 12,000 driving scenarios to figure out what makes someone actually use a mobile coupon versus just swiping it away.

## The Data

The dataset consists of  12,684 real survey responses from the UCI Machine Learning Repository. Each response describes a driving scenario:

- **Who's driving**: Age, income, occupation, marital status, how often they visit bars/restaurants/coffee shops
- **What's happening**: Where they're going, who's in the car, time of day, weather, temperature
- **The coupon**: What type (bar, coffee house, cheap/expensive restaurants, takeout) and when it expires (2 hours or 1 day)

The survey collected responses for 5 coupon types, with bar coupons (2,017) and coffee house coupons (3,996) being the focus of this analysis.


### Summary

About **57% of people accepted coupons** (7,210 out of 12,684), which is actually pretty good. More than half! But not all coupons perform equally, and the "who" and "when" matter a lot.

### Bar Coupons:

Bar coupons have a **41% acceptance rate** (827 out of 2,017) - noticeably lower than average. Turns out, getting someone to detour to a bar is tricky. Here's what I discovered:

**1. If you don't already go to bars, you won't start because of a coupon**
   - Regular bar-goers (>3 times/month): **77% acceptance**
   - Occasional or never: **37% acceptance**
   - That's a **40 percentage point gap**! You can't create bar habits with coupons - you can only reinforce them.

**2. Age + habit = winning combo**
   - Drivers over 25 who visit bars regularly: **69.5% acceptance** (420 people)
   - Everyone else: **33.5% acceptance** (1,597 people)
   - Makes sense - older bar-goers are more established in their routines.

**3. Kids in the car? Forget about it.**
   - Regular bar-goers without kids as passengers: **71.3% acceptance**
   - Everyone else: **29.6% acceptance**
   - A **42 point difference**! Nobody's taking their kids on a bar detour, coupon or not.

**4. The perfect storm**

   If someone meets ANY of these criteria, they're way more likely to accept (58.9% vs 29.8%):
   - Goes to bars regularly + no kids in car + not widowed, OR
   - Goes to bars regularly + under 30, OR
   - Eats out at cheap restaurants often (>4/month) + makes under $50K

**The takeaway**: Don't waste bar coupons on families or people who don't already frequent bars. Focus on the regulars when they're in social situations.

### Coffee House Coupons: Better Success Rate

Coffee house coupons do better at **50% acceptance** (analyzing 3,996 coupons), hovering right around the average. The patterns here are fascinating:

**1. Coffee people love coffee coupons (shocker!)**
   - Regular coffee shop visitors (>1/month): **66% acceptance** (1,922 people)
   - Rare/never visitors: **35% acceptance** (2,074 people)
   - **31 point gap** - again, habits matter. If you're not a coffee person, a coupon won't make you one.

**2. Send it in the morning, seriously**
   - **10AM delivery shows the highest acceptance by far**
   - Makes total sense - that's when people actually want coffee
   - Evening coffee coupons? Much lower redemption. Read the room!

**3. You need time to make a coffee stop**
   - Best response: When people have **"No Urgent Place"** to go
   - Worst response: People driving to work (they're already late!)
   - Leisure + coffee coupon = success

**4. Who's in the car matters here too**
   - High acceptance when alone or with friends
   - Lower with kids (coffee shops aren't kid zones)
   - Moderate with a partner

**The takeaway**: Coffee coupons work best in the morning for people who already drink coffee and have a flexible schedule. Don't send them to rushed commuters or families.

## The Big Patterns

### What Works Across ALL Coupon Types

**1. You can't change habits with coupons, only reinforce them**

The strongest predictor of whether someone accepts a coupon? They already go to that type of place. Every single time. Stop trying to convert non-customers - focus on keeping your existing customers happy.

**2. Read the social situation**

Context is everything. Bar coupons bomb when there are kids in the car. Coffee coupons work great when people are alone or with friends. Match the venue to the social situation or you're wasting money.

**3. Timing is make-or-break**

- Coffee in the morning? Yes.
- Coffee at 6PM? Meh.
- Bar coupons to someone rushing to work? Hard pass.
- Bar coupons in the evening when someone's out with friends? Now we're talking.

**4. Budget-conscious regulars are your goldmine**

People who already eat out frequently AND have lower incomes (<$50K) see coupons as a way to maximize value. They're already spending - you're just helping them stretch their dollar.

## If You're Actually Marketing These Things

### Bar Coupons: Who to Target

- **Send to**: People who already hit bars 3+ times a month, ages 25-40, when they're NOT with kids
- **When**: Evening hours (6PM+), weekends
- **Message**: "Your regular spot" vibes - make them feel recognized, not like you're trying to change them
- **Never send to**: Families with kids, morning drivers, people clearly heading to work

### Coffee Coupons: Timing is Key

- **Send to**: Regular coffee drinkers (1+ visits/month), when they're alone or with friends and have time
- **When**: Morning rush (7-11AM) - that's when people want coffee!
- **Message**: Make it quick and easy, part of their routine
- **Pro tip**: Use 2-hour expirations for morning coupons to create urgency
- **Loyalty angle**: Your frequent visitors are super responsive - don't ignore them for "new customer" deals

### What Actually Works

**Do this:**
- Split your audience by how often they already visit these places (this matters more than anything else)
- Send coupons when people naturally want that thing (coffee = morning, bars = evening)
- Check who's in the car before sending bar coupons
- Target people with flexible schedules, not stressed commuters
- Reward your regulars - they're the ones who'll actually use it

**Stop doing this:**
- Trying to get non-bar people to suddenly go to bars (it won't work)
- Sending coupons at random times hoping someone bites
- Ignoring whether the situation makes sense (no bar coupons to someone with kids!)
- One-size-fits-all timing (what works for coffee doesn't work for bars)

## How I Did This

### Cleaning Up the Data

The dataset had some missing values to deal with:

- **The `car` column**: 99% missing (basically useless) → Deleted it
- **Venue frequency columns** (bar visits, coffee visits, etc.): 1-2% missing per column
  - Bar: 107 missing (0.84%)
  - CoffeeHouse: 217 missing (1.71%)
  - CarryAway: 151 missing (1.19%)
  - RestaurantLessThan20: 130 missing (1.02%)
  - Restaurant20To50: 189 missing (1.49%)

For the venue columns, I used **mode imputation** - basically filling in the blanks with the most common answer. Why? Because:
- Only 1-2% of data was missing per column
- These are categorical (like "never", "less than 1", "1-3 times", etc.)
- Most people are infrequent visitors, so using the mode makes sense
- Keeps all 12,684 observations in the analysis for stronger results

### The Analysis Process

1. **Explored everything**: Looked at distributions, patterns, missing data
2. **Focused on bar coupons first**: Broke down acceptance rates by different factors (age, visit frequency, who's in the car, etc.)
3. **Applied learnings to coffee coupons**: Tested if the same patterns held (they mostly did!)
4. **Identified universal truths**: Found what works across all coupon types

## Tools I Used

Standard Python data science stack:
- **pandas** - data wrangling
- **numpy** - number crunching
- **matplotlib** - making charts
- **seaborn** - prettier charts

## What's in This Repo

- `[prompt.ipynb](https://github.com/gsphanikumar/couponanalysis/blob/main/prompt.ipynb)` - The full Jupyter notebook with all the code, analysis, and visualizations
- `data/coupons.csv` - The raw survey data (12,684 responses)
- `images/` - Charts I generated:
  - Coupon type distribution
  - Temperature patterns
  - Coffee acceptance by time of day
  - How passenger type and destination affect acceptance
- `README.md` - This document you're reading

## Bottom Line

**Stop trying to change people's habits with coupons.**

The data is crystal clear: coupons work when they reinforce what people already do, not when they try to create new behaviors. Send bar coupons to bar people. Send coffee coupons in the morning to coffee people. Match the timing and social situation to what makes sense. Your existing customers are your best bet - they're the ones who'll actually use these things. Focus on keeping them happy instead of wasting resources trying to convert people who were never interested in the first place.
