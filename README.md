# Allied Therapy Conversion Dashboard · Power BI

**About 1,000 interested clients, 18 conversions.** A six-page healthcare analytics dashboard diagnosing why health-check clients at a multi-specialty wellness centre (anonymised as **Center J**) rarely take up allied therapies. It sizes the untapped demand and sets out a path to more than double conversions.

**🔗 [View the dashboard site](https://alekhyapinnamraju.github.io/CenterJ-Allied-Therapy-Dashboard/)** · [PDF](CenterJ_Dashboard.pdf) · Author: **Alekhya Pinnamraju**

| 0.43% | ~1,000 | 1.8% | +41% | 7 → 27 |
|:---:|:---:|:---:|:---:|:---:|
| package clients who took a therapy | estimated interested clients | of that demand captured | interest after one briefing (p = 0.016) | monthly bookings after intervention |

---

### 1 · Executive overview
The two biggest leaks: knowing the centre offers the service, and turning interest into an enquiry.
![Executive overview](screenshots/1-executive-overview.png)

### 2 · Conversion leaks
60 of the 83 aware clients didn't know the centre offers allied therapies; fewer than 1 in 200 package clients converts.
![Conversion leaks](screenshots/2-conversion-leaks.png)

### 3 · Awareness & interest
Displays and doctors drive awareness; staff barely do. A standard briefing lifted interest by 41%, and no one lost interest.
![Awareness and interest](screenshots/3-awareness-interest.png)

### 4 · Demand opportunity
Survey rates applied to 4,181 package clients: about 1,000 interested, 18 converted, 985 untapped.
![Demand opportunity](screenshots/4-demand-opportunity.png)

### 5 · Footfall heat map & visibility
The busiest zones carry no allied-therapy material, and 57% of weekday footfall never sees it.
![Footfall heat map](screenshots/5-footfall-heat-map.png)

### 6 · Recommendations & impact
Five actions, each tied to a measured leak, with a KPI to track and a path from 18 to 42 conversions.
![Recommendations](screenshots/6-recommendations.png)

---

## About the project
Internship project (operational research and internal marketing). The business questions were:
1. Where do clients drop off on the way from awareness to booking?
2. Which awareness channels work?
3. Does briefing clients on the therapies raise interest?
4. How much demand goes untapped, and why is it lost?
5. What should management do about it?

**Data**
- Client survey, n = 100, including responses before and after a briefing.
- Billing records: package → therapy (18 / 4,181) and OPD → hydration (33 / 529).
- Zone observation: W1–W7, on a weekday and a Saturday.
- Monthly allied-service bookings.

All data is aggregated, and the centre is anonymised.

**Method**
- **Data model:** a star schema with about 60 DAX measures.
- **Statistics:** an exact McNemar test for the paired briefing effect, and a Wilson 95% confidence interval for conversion.
- **Demand estimation:** survey interest rates (17% unprompted, 24% after the briefing) applied to the 4,181 package clients.
- **Denominators:** each rate is measured against the right base, and separate populations are never combined.

**Caveats**
- The demand figures are estimates from a 100-person sample.
- 7 → 27 compares an average month with a single month, so it shows an association, not proof of cause.
- Footfall records presence in a zone, not whether a client saw the material.

## Project files
| File | What it is |
|---|---|
| [`CenterJ_Dashboard.pdf`](CenterJ_Dashboard.pdf) | Static six-page copy |
| [`CenterJ_Dashboard.pbip`](CenterJ_Dashboard.pbip) | Opens the project in Power BI Desktop |
| [`CenterJ_Dashboard.SemanticModel/`](CenterJ_Dashboard.SemanticModel/definition) | Data model: TMDL tables, relationships, DAX measures |
| [`CenterJ_Dashboard.Report/`](CenterJ_Dashboard.Report/definition) | Report pages and visuals (PBIR) |
| [`index.html`](index.html) | Source of the dashboard site |

**To open:** download the repository, open `CenterJ_Dashboard.pbip` in a recent version of Power BI Desktop and click **Refresh**. The data is embedded in the model.

**Tools:** Power BI Desktop (PBIP / TMDL / PBIR) · DAX · Power Query (M)
