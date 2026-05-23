# Banking-Financial-Transactions-Performance-Dashboard

## Project Overview
This Power BI repository contains an end-to-end banking analytics solution built to monitor transaction volumes, track account liquidities, and audit interbank transfer metrics. 

The dashboard provides financial operations teams with deep visibility into how capital moves across different geographic sectors (major Indian financial hubs), various currencies (USD, EUR, GBP, INR), and different transaction channels. It effectively translates complex relational banking ledgers into highly interactive, clear visual representations.

---

## Core Features & Interactive Capabilities

### 1. Dynamic Metric & Chart Toggling
* Incorporates custom **Power BI Bookmarks and Selection panes** via a group of four navigation buttons: `Line Chart Amounts`, `Column Chart Amounts`, `Line Chart Balance`, and `Column Chart Balance`. 
* This allows users to switch between viewing absolute transaction amounts or remaining ledger balances in their preferred format without cluttering the canvas.

### 2. Multi-Currency Financial Matrix
* Includes a robust cross-tabular matrix tracking transaction metrics (`Amount` and `RemainingBalance`) categorized dynamically across:
  * **Bangalore** (EUR)
  * **Delhi** (USD)
  * **Hyderabad** (GBP)
  * **Mumbai** (INR)
* Employs soft heat-map conditional formatting to track higher-density financial movements month-over-month.

### 3. Comprehensive Granular Filtering
To support ad-hoc auditing, the canvas hosts 10 independent dimensional slicers:
* **Banking Layers:** `BankNameSent`, `BankNameReceived`
* **Demographics:** `City`, `Gender`, `Age Group`
* **Channel Infrastructure:** `DeviceType`, `PaymentMethod`, `TransactionType`
* **Intent Context:** `Purpose`, `MerchantName`

---

## Technical Architecture & Stack
* **BI Platform:** Power BI Desktop
* **Data Cleansing & Transformation:** Power Query (used for standardization of date periods, consolidation of multi-currency codes, and schema alignment).
* **Modeling & Interactions:** Advanced DAX measures for dynamic balance calculations, paired with object-level interaction edits to guarantee clean filtering across disconnected financial elements.

---

## How to Explore the Project
1. **Toggle the Viewports:** Click on the `Column Chart Balance` or `Line Chart Amounts` buttons at the top right of the main visual to watch the core chart dynamically transform its structural metrics.
2. **Track a Fraud/Channel Pattern:** Use the `DeviceType` and `PaymentMethod` slicers simultaneously to see if certain banks or cities experience heavier traffic on mobile vs. desktop channels.
