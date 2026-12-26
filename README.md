# Marketing Dashboard: Web, Email, and Bookings

**Where it started.** In 2021 I worked with the marketing team at a travel company. Sales reporting was the easy part, because that data came from a SQL database. Marketing's questions were harder. They wanted to know what people looked at on the website, which emails worked, and how that connected to who booked. Nothing tied those together.

I built the company's first email marketing dashboard, got web data into a BI tool that had no built-in way to accept it, and used fuzzy matching to connect what people looked at with what they booked. Along the way, I found that the IDs for one of the company's most important customer segments weren't being saved at all.

> **About the data:** The original work and data stayed with the company. This repo recreates the ideas from memory with sample data: every visit, booking, email, and signup is made up. The destinations are real places, but the numbers say nothing about any real company.

![Dashboard preview](dashboard_preview.png)

## The problem

Three sources, and no shared key:

| Source | What it knew | What got in the way |
|---|---|---|
| Google Analytics | Who was visiting, and which pages | No native connection to our BI tool |
| Bookings | Where people went, and what segment they were in | Trip names didn't match the website's page names |
| Email | Opens, clicks, bounces, and unsubscribes | Not connected to signups |

## How I approached it

```mermaid
flowchart TB
  subgraph src["The sources"]
    direction LR
    A[Web traffic<br/>Google Analytics] ~~~ B[Bookings] ~~~ C[Emails and signups]
  end
  subgraph match["The matching"]
    direction LR
    D[Clean up<br/>the names] --> E[Score against one<br/>list of destinations] --> F[A person checks<br/>the low scores]
  end
  subgraph use["What it made possible"]
    direction LR
    G[Looked vs. booked<br/>by destination] ~~~ H[Segments and<br/>ad audiences] ~~~ I[Top and bottom<br/>5 emails]
  end
  src --> match --> use
  classDef s fill:#DDEBF7,stroke:#1F3864,color:#1F3864
  classDef m fill:#E2EFDA,stroke:#375623,color:#375623
  classDef u fill:#FFF2CC,stroke:#7F6000,color:#7F6000
  class A,B,C s
  class D,E,F m
  class G,H,I u
  style src fill:#F3F8FC,stroke:#1F3864,color:#1F3864
  style match fill:#F4F9F1,stroke:#375623,color:#375623
  style use fill:#FFFBF0,stroke:#7F6000,color:#7F6000
```

**Mock it up first.** Before building anything, I mocked up the combined data in Google Sheets and took it to the marketing team. Is this data you'd want to see? Is this data you don't? It's much cheaper to change a mockup than a dashboard.

**Get Google Analytics into the BI tool.** There was no native connection, and even the outside experts I worked with weren't sure how to do it. I kept testing until I got it working. The data had to be pulled in a certain way, and in a certain order, before it would connect to everything else.

**Match the names.** The same place showed up many ways: a page address, a trip name, a typo. I used fuzzy matching on locations, so we could compare where people were looking on the website with where they were booking, and which segment they came from.

**Notice what's missing.** Group trips were a key segment, with a lot of repeat business, and the group ID was how you'd recognize them for reporting and email. When I went looking for those IDs, they were blank. No report had flagged it. It took looking in the database itself to see that the field was empty. Once we could see it, it got fixed.

**Put it to use.** Those segments were uploaded to Facebook and Google Analytics. For email, the dashboard highlighted the top and bottom 5 over 30 days, so the team could see at a glance what was working and what wasn't.

## How the matching works here

This version does the fuzzy matching with spreadsheet formulas. I don't remember the exact method I used in 2021, so this shows the idea, not the original code.

Each destination name is split into two-letter pairs. The score is the share of those pairs found in the messy name:

| Name as found | Best match | Score | What happens |
|---|---|---|---|
| `/tours/tuscany_hill_towns` | Tuscany | 100% | Matched |
| `/blog/loire-vally-packing-list` | Loire Valley | 82% | Matched, typo and all |
| `Burgandy` | Burgundy | 71% | Matched, barely |
| `ISL Northern Lights` | None | 20% | A person sets it to Iceland |
| `/gift-cards` | None | 17% | A person marks it "Not a destination" |

Anything under 70% goes to a person instead of being guessed. The cutoff is an input, so you can move it and watch what changes.

## What's in this repo

| Tab | What it does |
|---|---|
| **Dashboard** | Headline numbers, looked vs. booked, bookings by segment, and the top and bottom 5 emails |
| **Analysis** | Inputs, key findings, tables by destination, segment, and email type, and the group ID check |
| **Name Match** | The fuzzy matching: every messy name, its scores, and any fix made by hand |
| **Audiences** | Segment and destination groups, with a minimum size. Counts only, no personal information. |
| **A-B Test** | New, not part of the original work: how I'd test an email today |
| **Destinations, Web Traffic, Emails, Signups, Bookings** | The sample data |

## The analysis

These findings come from the sample data in this repo:

1. **Croatia got looked at but not booked.** It drew 14% of visits and only 6% of bookings. I'd check price, dates, and the trip page before spending more to send people there.
2. **Iceland was the opposite,** with 4% of visits and 11% of bookings. The people who find it book it, so it may deserve more attention on the site.
3. **The most opened emails weren't the ones that brought signups.** Offers had the best open rate, at 29%, but only 1.9 signups per 1,000 delivered.
4. **Traveler stories brought the most signups,** at 5.4 per 1,000 delivered, with an open rate of only 20%. Judged on opens alone, they'd have looked like the weakest emails.
5. **Matching did most of the cleanup, but not all of it.** 46 of 55 names were matched by score. The other 9 needed a person.
6. **70% of signups could be tied to an email.** The rest had no campaign code, so they're left uncounted instead of guessed.
7. **37 of 55 group bookings had a blank group ID.** Groups were 13% of bookings but 47% of travelers, so a small-looking gap was hiding the segment that mattered most. In the sample data, IDs start saving in mid-September, so you can see the fix take hold.

## What I learned

- **Blank data doesn't announce itself.** Reports still ran and totals still added up. You only find a gap like that by asking what should be there.
- **QA matters, and manual QA still has a place.** Code only catches what you tell it to look for. If the check itself is wrong, or nobody thought to write it, everything passes and the data is still wrong. Sometimes a person has to open the table and look.
- **The hard part is the join.** Each source was fine on its own. The value came from connecting them.
- **No native connection doesn't mean no connection.** Sometimes nobody has the answer yet, and you test your way to it.
- **Show people a mockup early.** It's the fastest way to find out what they need.
- **Matching needs a person at the edges.** Let the score handle the easy ones, and send the rest to someone who knows the business.

## What I'd do differently today

- **Agree on the decision first.** I don't know what the team changed because of this dashboard. Today I'd agree up front on what decision it should drive, then check back on whether it did.
- **Test, don't just compare.** The top and bottom 5 emails went out on different days, about different trips, so any of that could explain the gap. The A-B Test tab shows how I'd do it now: work out how many people are needed, split them at random, change one thing, and check whether the difference is bigger than chance.
- **Automate the check, and keep the manual one.** A daily count of missing group IDs would flag that gap quickly, and the Analysis tab has a version of it. I'd still pull a few real records by hand on a schedule, to catch what the check wasn't written to find.
- **Tag every link.** Campaign codes on every email link would close most of the gap in finding 6.
- **Automate the pull.** I'd schedule the Google Analytics export into a database and join it there.
- **Move the matching into code.** SQL or Python, under version control, with a saved list of known names so nobody fixes the same typo twice.
- **Build consent in.** Before uploading any audience to an ad platform, I'd confirm people agreed to it, and send as little as possible.

## Related

- [Matching Dashboard](https://github.com/armcclary/matching-dashboard-2021): another 2021 project, a team performance dashboard built in Excel.
- [Lending Library Tracker](https://github.com/armcclary/lending-library-tracker): the checkout system and analysis for a nonprofit's baby carrier lending library.
- [Meetup Operations Tracker](https://github.com/armcclary/meetup-operations-tracker): how that nonprofit's meetups and biggest yearly event ran.

## Files

- `Marketing_Dashboard.xlsx`: the workbook. It's all formulas and standard charts, so it opens in desktop Excel, Excel for the web, or Google Sheets.
- `dashboard_preview.png`: a screenshot of the Dashboard tab.

## About

Built by **Amanda McClary** ([LinkedIn](https://www.linkedin.com/in/amanda-mcclary/) · [GitHub](https://github.com/armcclary) · [Tableau Public](https://public.tableau.com/app/profile/amanda.mcclary/vizzes)).
