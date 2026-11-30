# Allied Therapy Conversion & Demand Dashboard (Power BI)

**Author:** Alekhya Pinnamraju
**Context:** Internship project (operational research and internal marketing) at a multi-specialty wellness centre in Pune, referred to here as **Center J**.
**Tools:** Power BI Desktop (PBIP / TMDL / PBIR), DAX, Power Query (M)

![Executive overview](screenshots/1-executive-overview.png)

## Business problem
Center J offers allied therapies (physiotherapy, yoga, acupuncture, psychological therapy and others) next to its health-check packages, but few clients take them up. The project set out to answer:
1. Where do clients drop off on the way from awareness to booking?
2. Which awareness channels work?
3. Does briefing clients on the therapies raise interest?
4. How much demand goes untapped, and why is it lost?
5. What should management do about it?

## Data
| Source | What it contains |
|---|---|
| Client survey (n = 100) | Awareness, awareness source, interest before and after a standard briefing, barriers, age band |
| Billing records (retrospective) | OPD → hydration (33 / 529) and health-check package → allied therapy (18 / 4,181) |
| Zone observation | Unique clients per zone W1–W7 on a weekday and a Saturday, plus the promotional material in each zone |
| Bookings | Allied-service bookings: ~7 per month before the intervention, 27 in October 2026 |

All data is aggregated, with no patient-level or identifying information. The centre is anonymised as "Center J".

## Key findings
- **Awareness of the offer is the bottleneck:** 83% of clients know allied therapies exist, but only 23% know Center J offers them.
- **Interest doesn't turn into action:** 24 clients were interested after the briefing, but only 4 enquired. 78% don't know how to book and 84% don't know the price.
- **Briefing works:** interest rose from 17 to 24 clients (+41%, exact McNemar p = 0.016) with no losses, and therapy selections rose 89%.
- **Untapped demand:** about **1,000** package clients are estimated to be interested, against **18** conversions, a **1.8%** capture rate.
- **Promotion is in the wrong place:** 57% of weekday footfall passes through zones with no allied-therapy material.
- Monthly bookings rose from about 7 to **27** after the intervention, a single-month comparison.

## Dashboard pages
| Page | Focus |
|---|---|
| 1. Executive overview | KPIs, before/after impact, conversion funnel |
| 2. Conversion leaks | Funnel drop-offs, billing conversion, therapy interest shift |
| 3. Awareness & interest | Channel effectiveness, briefing effect (paired test) |
| 4. Demand opportunity | Demand estimation vs tapped, interest by therapy, awareness gap by age, barriers |
| 5. Footfall heatmap | Zone footfall vs promotional visibility |
| 6. Recommendations & impact | Five-point action plan, KPIs and path from 18 to 42 conversions |

| | |
|---|---|
| ![](screenshots/2-conversion-leaks.png) | ![](screenshots/3-awareness-interest.png) |
| ![](screenshots/4-demand-opportunity.png) | ![](screenshots/5-footfall-visibility.png) |

![Recommendations](screenshots/6-recommendations.png)

## Methodology
- **Data model:** a star schema of fact tables, dimension tables (therapy, age band, zone) and a dedicated measures table holding about 60 DAX measures.
- **Denominators:** awareness and barriers are % of the 100 respondents; interest is measured against the 83 aware clients; the enquiry rate is measured against the 24 interested clients. Weekday and Saturday counts are never added together.
- **Statistics:** the briefing effect uses an exact McNemar test on the paired responses (7 gained interest, 0 lost it). The package conversion rate has a Wilson 95% CI of 0.27–0.68%.
- **Demand estimation:** survey interest rates (17% unprompted, 24% after the briefing) are applied to the 4,181 package clients, and "converted" is the actual number of billing matches. These are estimates from a 100-person survey, not counts.
- **Derived values:** the age-band sizes (29/27/22/11/11) are the only integer sizes that reproduce every published age-band percentage.

## Limitations
- The data is in summary form, so cross-filtering is limited.
- Post-briefing interest was measured immediately after the briefing, with no control group or follow-up.
- The 7 → 27 rise in bookings compares an average month with a single month, so it shows an association, not a proven effect.
- Footfall records whether clients were present in a zone, not whether they noticed the material there.

## How to open
1. Download or clone the repository.
2. Open `CenterJ_Dashboard.pbip` in Power BI Desktop. A recent version is needed for the PBIR format.
3. Click **Refresh**. The data is embedded in the model, so no connections are needed.

A static version is available as [`CenterJ_Dashboard.pdf`](CenterJ_Dashboard.pdf).
