---
layout: default
title: Freight costs at month-end
---

[Back to projects](../#projects)

# Freight costs at month-end

## Executive summary

How much freight cost is missing from the invoice report at month-end? In the 2022–2024 course data, invoices arrived after the shipping month closed for **47.5% of records**. Those records accounted for **75.3% of charges**. Across 36 monthly closes, that adds up to $2.01 billion of the eventual $2.67 billion in charges. Each shipment counts once.

For OM 621, I used a Mattel consulting scenario to frame the decision, tested invoice timing in Python and built a Power BI report to compare shipping modes. I would start a pilot on one container route. Less-than-container-load invoices took an average of 60.5 days to arrive, compared with one day for parcels.

The scenario is hypothetical. The figures come from the course dataset and describe historical billing patterns. They do not represent Mattel’s actual spending.

[View the project on GitHub](https://github.com/marcorocha-nam/OM621-Assignments) or [download the full OM 621 project (ZIP)](./OM621-Assignments.zip)

## Assignment 1 · A three-minute briefing for the supply chain director

Imagine it’s the last Friday of November. A container of dolls and toy cars has left the factory. The retailer expects both product lines before the holidays. The carrier hasn’t sent the bill yet. When you open the budget report, both teams appear to have money left. Can you afford to send the next order by air?

That one missing invoice makes the question harder than it looks. Two teams share the container. Neither knows how much of the bill will land in its budget. If both spend the apparent balance today, Finance may discover the overrun in January, long after anyone can change the shipping plan.

I’d give the two product managers a shared view of the shipment as soon as it leaves. Operations would record the route, carrier, service level and products on board. Finance would agree on how to split the cost. If the contract gives us a rate, we’d add the expected surcharges. For a spot shipment, we’d use a comparable recent move and flag the estimate for review.

Now imagine opening that report again. You see the bills already received alongside the estimated cost of freight still awaiting an invoice. You can see what each division has left and which estimates are uncertain. Before approving air freight, you can ask whether the retailer needs the whole order immediately. Perhaps a small air shipment protects the delivery date while the balance travels by ocean.

At the next planning meeting, we’d look three months ahead. Which orders could we consolidate? Which delivery commitments leave us no room to change modes? Where would a higher surcharge put a division over budget?

When the carrier bills us, Accounting would replace the estimate with the actual charge. We’d keep the difference and investigate repeated misses. That protects us from counting the same shipment twice and helps us spot a missing surcharge or an outdated rate.

I’m asking for a pilot covering one product line, one import route and the domestic delivery leg. We’ll measure how close the estimates come to final bills and whether managers receive them before the next shipping decision. If the numbers arrive too late to change an order, we’ll know exactly what to fix before expanding.

### Storyboard

[![Six panels showing shipment timing, missing costs, budget ownership, the outlook, reconciliation and the pilot decision](storyboard.png)](storyboard.png)

The first three panels follow the shipment from dispatch to its budget owner. The last three show the three-month outlook, how an invoice replaces an estimate and the decision to test the process on one lane.

## Assignment 2 · Python notebook demo

Open the executed notebook in the project download. In Question 4, compare the delay distributions for container and parcel shipments. Delay measures days from shipping to invoicing. It says nothing about whether a delivery reached the customer on time.

[![Invoice delay in days by transportation mode](q4_delay_mode_after.png)](q4_delay_mode_after.png)

The overall correlation between invoice amount and delay is 0.56. Within individual modes, the measurable correlations range from −0.007 to 0.020. A single rule that assigns higher costs to older shipments would miss this distinction. I would compare a shipment with others using the same mode first.

In Question 5, use shipping month to identify when the work occurred. November 2024 had the highest total, about $123.3 million. The final notebook cell compares each invoice date with the last day of the shipment’s month. It counts 99,202 of 208,799 records that crossed that cutoff.

[![Monthly billed cost grouped by shipping date from 2022 through 2024](q5_monthly_total_after.png)](q5_monthly_total_after.png)

## Assignment 3 · Power BI walkthrough

<a class="pbix-download" href="./transportation.pbix" download="transportation.pbix">Download the Power BI dashboard (.pbix, 4.4 MB)</a>

Open the file in Power BI Desktop to explore the filters. Select any screenshot below to view it at full size.

### Transportation Cost Overview

[![Transportation costs by site, shipping mode and region](overview.png)](overview.png)

Container shipments accounted for 84% of transportation costs. Louisville had the highest total at $1.24 billion. Select a year to compare the regional breakdown.

### Delay Analysis

[![Average invoice delays and five-day distributions by shipping mode](delay.png)](delay.png)

Invoices arrived an average of 60.5 days after shipping for less-than-container loads, compared with 30.6 days for full containers. Filter by site or division to see how the gap changes.

### Forecasting by Mode

[![Standard Air monthly costs for 2022 through 2024 and the 2025 forecast](forecast.png)](forecast.png)

With **Standard Air** selected, the solid line shows monthly costs from 2022 through 2024. The dashed line shows the 2025 forecast. The shaded band marks the 95% confidence interval.

Select the information icon in the report to open **Data, Terms & Definitions** for the glossary, data sources and forecast method.

[Back to projects](../#projects)
