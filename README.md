Token-to-Installation Operations Tracker (Excel)

An Excel operations dashboard that tracks every customer request ("token") from first contact to installation, shows where work is stuck, and checks whether installation stock and installer capacity can keep up.

All data in this project is synthetic. It is modelled on a generic subscription-style installation business (such as cooling or appliance installation). It does not contain real company, customer or employee data.

Business problem

In multi-stage installation businesses, a customer request passes through several teams: verification, quotation, payment, site assessment (SRA), credit risk analysis (CRA), clearance and installation. Delays at any stage are hard to see in a flat list, and owners often learn about a stock shortage only after a customer has been promised a date.

What this project answers
How many tokens sit at each stage, and which team owns them?
How long does each stage take, and where do tokens breach the time benchmark?
Why do tokens drop out?
Are installations delivered early, on time or late against the promised date?
Can each city's stock and installer teams clear the awaiting-installation backlog?
Dashboard preview
<!-- dashboard.png -->

Dashboard

Data
Item	Detail
Records	400 tokens, raised 1 Oct to 10 Dec 2026 (synthetic)
Cities	Mumbai, Pune, Bengaluru, Delhi NCR, Hyderabad
Stages	Verification, Quotation, Full payment, SRA, CRA, Clearance, Installation
Sheets	Dashboard, Pivots, Sorted (calculated columns), Tokens (raw), City_Stock, Data_Dictionary, Stock_vs_Demand, Matured_Conversion

Data cleaning: removed 4 duplicate token rows from the raw 404, filled 5 blank BDM names as "Unassigned", and replaced zero placeholders in the pending-owner column with "Closed".

Method
Excel formulas compute elapsed hours between stages and classify each installation as early, on time or late versus the promised date.
Pivot tables and pivot charts summarise stage counts, drop reasons, cities and months. Slicers filter the dashboard.
SUMIFS and COUNTIFS drive the stock-versus-demand and matured-conversion views.
Key findings (synthetic data)
Pipeline: of 400 tokens, 138 are installed (34.5%), 53 dropped (about 13.3%), and 95 are awaiting installation.
Matured view: counting only tokens raised at least 30 days before the 12 Dec 2026 as-of date, 73 of 243 are installed (30.0%) and 34 dropped (14.0%).
Drop reasons: "Customer deferred payment" is the largest reason, 31 of the 53 dropped tokens.
Delivery against promise: of 138 installed, 85 were late, 32 early and 21 on time.
CRA time: 204 of 233 cleared tokens (87.6%) took longer than the 24-hour benchmark. This benchmark is an assumption of this project, not a published standard.
Stock vs demand: Pune is 8 units short with no inbound stock. Hyderabad has enough stock but needs about 10.8 days of installer capacity to clear its backlog.
Assumptions and limits
Data is synthetic, so findings illustrate the method and are not benchmarks for any company.
The 24-hour CRA benchmark is an assumption.
Quote-to-payment time is customer-driven and is not treated as an internal breach.
Stock view assumes stock is not reserved elsewhere and inbound units arrive within 7 days.
The as-of date (12 Dec 2026) is an assumption.
How to use
Download the workbook and open it in Excel.
Go to Data > Refresh All after changing any data.
Use the slicers on the Dashboard to filter by city, month or stage.
Change the yellow cells in Stock_vs_Demand and Matured_Conversion to test other thresholds.
Skills shown

Excel (pivot tables, slicers, SUMIFS, COUNTIFS, calculated columns), data cleaning, operations analytics, TAT and SLA analysis, dashboard design.

About

Built by Prasad Bhanushali, an operations and customer support professional moving into data analytics. LinkedIn · GitHub
