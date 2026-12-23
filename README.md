# Pharmacy Inventory Dashboard — Power BI

An Arabic-language (dynamic) inventory dashboard for a pharmacy (صيدلية الحياة), built in Power BI. It tracks stock, product value and supplier breakdowns, and lets you drill into any number to see what drives it.

## What it answers

- How much stock the pharmacy holds, and what it is worth
- Which suppliers hold most of the stock and the value
- How many products are high-value versus low-value
- What sits behind any total, using a decomposition tree

## Overview

Total quantity, total price, average product price and product count, with stock per supplier, the high-value versus low-value split, products in stock against capacity, and price by supplier.

![Overview](images/overview.png)

## Drill-down

A decomposition tree that breaks any total down by product and supplier, so a single figure can be traced to the products behind it.

![Why](images/why.png)

## Supplier breakdown

![Quantity by supplier](images/by-supplier-quantity.png)

![Value by supplier](images/by-supplier-value.png)

![Product count by supplier](images/by-supplier-products.png)

![Price by supplier](images/by-supplier-price.png)

## Built with

- **Power BI Desktop** — data modelling, DAX measures, report design
- Custom Arabic report theme and right-to-left layout

## Data model and DAX

The report is built on a related data model with DAX measures rather than a single flat table.

## Data cleaning

The source data went through a cleaning step before modelling, so the measures are built on consistent names, types and categories.

## Files

- `images/` — the six dashboard pages
- `pharmacy-dashboard.pdf` — full export
