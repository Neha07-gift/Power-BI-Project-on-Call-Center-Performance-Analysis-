# Power-BI-Project-on-Call-Center-Performance-Analysis-

**Project Overview:**

This Power BI dashboard provides a comprehensive analysis of call center performance metrics over a specific operational period (January 2024). It is designed to help operations managers and team leads monitor service level agreements (SLAs), track customer satisfaction (CSAT), analyze call volumes across geographic locations, and understand customer sentiment trends.

**Key Performance Indicators (KPIs):**

The top section of the dashboard features high-level summary cards that track core operational metrics:

Total Calls: 70 inbound/outbound calls handled.

Avg Call Duration: 26.26 minutes 

Avg CSAT: 5.33 out of 10 (overall customer satisfaction score).

Total Cities Covered: 57 cities.

Total States Covered: 29 states.

Total Channels: 4 communication channels utilized.

**1. Trend & Volumetric Charts:**

**Total Calls by Day (Line Chart):**

Purpose: This chart visualizes temporal trends by tracking daily call volumes over the course of the month.

X-Axis: Days of the month (spanning from day 0 to day 40 on the scale).

Y-Axis: Total number of calls per day (ranging from 0 to 5).

Insights: The line reveals a steady baseline of 2 calls per day, punctuated by sharp, volatile spikes where call volume doubles or more (reaching peaks of 4 and 5 calls on specific days). This helps management identify specific high-traffic days that may require heavier staffing.

**Total Calls by City (Clustered Column Chart):**

Purpose: To isolate call volumes down to a granular municipal level.

X-Axis: Individual cities (e.g., Minneapolis, Charleston, Chicago, Columbus, Fort Miller).

Y-Axis: Total Call count.

Insights: Minneapolis stands out as the highest volume city on the visible chart axis (with a call count above 2), while the subsequent cities level off with a perfectly flat distribution of 2 calls each. This indicates a highly distributed customer base with a minor concentration in Minneapolis.

**2. Categorical & Sentiment Breakdowns:**

**Total Calls by Channel (Donut Chart):**

Purpose: To illustrate the share of communication mediums customers use to contact the call center.

Segments:

Call-Center: Holds the largest operational share at 31.43% (22 calls).

Chat: The second largest driver (23 calls listed in the legend, though the visual weight puts Call-Center/Chat neck-and-neck).

Web & Email: Represent the remaining chunks of the donut wheel.

Insights: Digital channels (Chat, Web, Email) collectively outweigh traditional phone-in calls, signaling that the digital service infrastructure is heavily relied upon by the user base.

**Total Calls by Sentiment (Pie Chart):**

Purpose: To evaluate the emotional tone and satisfaction levels of incoming calls based on text or voice sentiment analysis.

Segments: Five distinct slices representing Negative, Very Negative, Positive, Neutral, and Very Positive.

Insights: The largest slices are dominated by Negative and Neutral sentiments (accounting for chunks of 29 and 15 calls respectively). This highlights that a vast portion of customer interactions are driven by friction, prompting a need for root-cause analysis on why customer sentiment leans heavily towards the negative spectrum.

**3. Performance & Operational Metrics:**

**Sum of CSAT Score by Response Time (Vertical Bar Chart):**

Purpose: To directly evaluate how SLA (Service Level Agreement) compliance impacts customer satisfaction scores.

X-Axis: Response Time categories (Within SLA, Below SLA, Above SLA).

Y-Axis: Cumulative CSAT score.

Insights: There is a massive, disproportionate concentration of high CSAT scores residing in the Within SLA bucket (approaching a cumulative score of 300). The moment a resolution falls to Below SLA or Above SLA, cumulative customer satisfaction craters. This proves a direct correlation between speed of resolution and overall customer happiness.

**State Performance Overview (Matrix Visual):**

Purpose: Provides a tabular, multidimensional view comparing geographic regions against three critical KPIs: Total Calls, Average CSAT, and Average Call Duration.

Key Columns: State name, Total Calls, Avg CSAT, Avg Call Duration.

Insights: This chart allows for quick cross-comparison. For example, while California and Texas both have the highest volume (9 calls each), California suffers from a much higher average call duration (35.78 mins) compared to Texas (34.89 mins), despite maintaining a higher CSAT score (6.00 vs 5.22). Meanwhile, Pennsylvania boasts a stellar CSAT of 7.75 with a low handle time of 21.00 mins.

**Total Calls by State (Map Visual):**

Purpose: Offers an immediate spatial awareness of where demand is originating geographically across North America.

Mechanic: The size of the blue data bubbles correlates to the volume of calls originating from that specific geographic region.

Insights: Bubbles are heavily scattered across the Eastern and Central United States, with a notable large bubble cluster on the West Coast (California), visually reinforcing the data provided in the State Performance matrix.

**Tools & Technologies Used:**

Power Query
DAX (Data Analysis Expressions)
Power BI Data Modeling

**Author:**

Neha | Aspiring Data Analyst | Power BI | SQL | Excel |
