# Power BI Spare Parts & Safety Stock Dashboard

A Power BI report analysing the spare parts warehouse of a maintenance company: what was consumed, by which device, when, and what should be kept in stock.

The report covers 2,016 service cases, 16 engineers, 977 distinct spare parts and 7 device categories, across roughly 5K spare parts in total (2.9K ordered, 1.7K in stock, 0.3K installed).

![Safety stock by part](5-safety-stock-by-part.jpg)

## What the report answers

- How many parts are in warranty versus out of warranty (about 1K in, 3K out).
- Which devices consume the most parts: TV, washing machine and refrigerator lead by a wide margin.
- How parts move through their lifecycle: ordered, in stock, installed, repaired, transferred, cancelled.
- Which parts and which months drive demand, and what that means for safety stock.

![Safety stock by month](6-safety-stock-by-month.jpg)

## Pages

**Cases Details** - case-level view: case number, part code, quantity, part name, device, engineer, month, warranty condition, part status and repair state.

**Overview** - parts in and out of warranty, parts by device, quantity by part condition, top engineers by quantity, and the monthly trend.

**Spare Parts** - quantity by engineer and repair state, by device, and by month.

**Safety Stock** - the most consumed part codes, split by part condition.

**Safety Stock by Months** - consumption per part code by month and by repair state, which is what the safety stock decision is based on.

## What I did

- Modelled the service-case data into a report-ready structure: cases, parts, devices, engineers, dates and part conditions.
- Wrote the DAX measures for quantities, counts and warranty splits.
- Built the five report pages and the month and category slicers.
- Identified the 50 most-demanded and the 30 most-used spare parts and tracked each part's monthly consumption, to set safety stock levels per part.

## Tools

Power BI Desktop (Power Query, DAX), Excel.

## About the data

The report was built on real service operations data. This repository only shows aggregated dashboard views. Case-level records, engineer names and the underlying source data are not published here.

---

Ahmed Ryad - [LinkedIn](https://www.linkedin.com/in/ahmed-ryad-b2786b317/) - Cairo, Egypt
