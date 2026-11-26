# Business Insights Dashboard \| Looker Enterprise

## Project Overview

Business Insights is an interactive Business Intelligence (BI) dashboard
developed in Looker Enterprise to analyze and visualize 2022 sales
performance for TheLook eCommerce.

The dashboard brings together key performance indicators (KPIs) and
analytical visualizations to help business stakeholders review revenue,
compare product categories, examine average sale prices, and explore
revenue by user-related geographic dimensions.

**Business objective:** Provide the VP of Finance with a centralized
view of 2022 sales performance to support trend analysis and business
decision-making.

------------------------------------------------------------------------

## Key Features

-   **Total Revenue KPI:** Displays total revenue for 2022.
-   **Revenue Trend Analysis:** Shows monthly total revenue by product
    category.
-   **Average Sale Price Analysis:** Compares average sale prices by
    product category.
-   **Geographic Revenue Analysis:** Displays total revenue using
    Country and State dimensions.
-   **Dashboard Filtering:** Includes a country filter.
-   **Year-Based Analysis:** Uses a Created Date filter for 2022.
-   **Multiple Visualizations:** Combines a single-value KPI, line
    chart, bar chart, and column chart.

------------------------------------------------------------------------

## Dashboard Overview

The completed dashboard contains four main visualizations:

  -----------------------------------------------------------------------
  Dashboard element       Visualization           Purpose
  ----------------------- ----------------------- -----------------------
  Total Revenue           Single Value            Displays total revenue
                                                  for 2022

  Total Revenue by        Line Chart              Shows revenue trends by
  Product Category                                month and product
                                                  category

  Average Sale Price by   Bar Chart               Compares average sale
  Category                                        price across product
                                                  categories

  Total Revenue by User   Column Chart            Analyzes revenue using
                                                  Country and State
                                                  dimensions
  -----------------------------------------------------------------------

### Reported KPI

**Total Revenue (2022): \$2,944,564.54**

### Analysis Fields

-   **Measures:** Total Revenue, Average Sale Price
-   **Dimensions:** Created Date (Month), Product Category, Country,
    State
-   **Filter:** Created Date --- year 2022
-   **Dashboard filter:** Country

------------------------------------------------------------------------

## Architecture & Workflow

The project uses Looker Enterprise's Explore workflow to select data
fields, apply filters, create visualizations, and assemble them into a
dashboard.

1.  **Explore the data**
    -   Open the `TheLook-GCDA` Explore section.
    -   Select the `Order Items` Explore.
2.  **Create the total revenue KPI**
    -   Select the `Total Revenue` measure.
    -   Filter `Created Date` to the year 2022.
    -   Choose the Single Value visualization and run the query.
    -   Save the result as a new dashboard named `Business Insights`.
3.  **Create the revenue trend chart**
    -   Select `Total Revenue` and `Created Date (Month)`.
    -   Pivot the `Category` dimension from Products.
    -   Filter `Created Date` to 2022.
    -   Choose a Line visualization and save it to the existing
        dashboard as `Total Revenue by Product Category`.
4.  **Create the average sale price chart**
    -   Select `Average Sale Price` and the product `Category`
        dimension.
    -   Filter `Created Date` to 2022.
    -   Choose a Bar visualization and set the row limit to 5.
    -   Save it to the dashboard as `Average Sale Price by Category`.
5.  **Create the geographic revenue chart**
    -   Select `Total Revenue` and the `Country` and `State` dimensions
        from Users.
    -   Filter `Created Date` to 2022.
    -   Choose a Column visualization and set the row limit to 10.
    -   Save it to the dashboard as `Total Revenue by User`.
6.  **Review the dashboard**
    -   Open `Business Insights`.
    -   Review the saved KPI and visualizations.
    -   Use the country filter to explore the dashboard data.

**Workflow:** Data Exploration → Field Selection → Date Filtering →
Visualization Development → Dashboard Integration → Business Insights

------------------------------------------------------------------------

## Tech Stack

  -----------------------------------------------------------------------
  Technology / Component              Role in the project
  ----------------------------------- -----------------------------------
  Looker Enterprise                   Business intelligence and dashboard
                                      platform

  TheLook-GCDA                        Explore environment used in the lab

  Order Items                         Explore selected for sales measures
                                      and date dimensions

  Looker Explore                      Selecting measures, dimensions,
                                      pivots, and filters

  Looker Visualizations               Creating the KPI and charts
  -----------------------------------------------------------------------

No programming language, external database, custom application
framework, or separate data-processing library is identified in the
supplied project documentation.

------------------------------------------------------------------------

## Installation & Usage

This project was created within a Looker Enterprise environment. The
supplied documentation does not describe a local installation,
deployment process, or command-line setup.

### Environment Requirements

-   Access to a Looker Enterprise instance.
-   Access to the `TheLook-GCDA` Explore section.
-   Access to the `Order Items` Explore and the relevant Users and
    Products fields.

### Usage

1.  Open the Looker Enterprise environment.
2.  Navigate to the `Business Insights` dashboard.
3.  Review the total revenue KPI.
4.  Explore monthly revenue by product category.
5.  Compare average sale prices by category.
6.  Review revenue using the Country and State dimensions.
7.  Apply the country filter to examine the available data.

------------------------------------------------------------------------

## Examples & Outputs

The supplied dashboard screenshot reports the following KPI and analysis
components:

  -----------------------------------------------------------------------
  Item                                Documented output
  ----------------------------------- -----------------------------------
  Reporting period                    2022

  Total revenue                       \$2,944,564.54

  Revenue trend                       Monthly revenue by product category

  Pricing comparison                  Average sale price by category

  Geographic analysis                 Total revenue using Country and
                                      State dimensions
  -----------------------------------------------------------------------

The dashboard is designed to help users:

-   Monitor total revenue for the selected reporting year.
-   Compare revenue trends across product categories.
-   Examine differences in average sale prices.
-   Explore revenue across geographic dimensions.
-   Filter dashboard results by country.

------------------------------------------------------------------------

## Summary & Impact

Business Insights demonstrates the use of Looker Enterprise to build a
consolidated sales-performance dashboard from the TheLook-GCDA Explore
environment.

The dashboard combines a headline revenue KPI with trend, pricing, and
geographic visualizations. It provides a single place to review the
documented 2022 sales metrics and explore the data using a country
filter.

### Skills Demonstrated

-   Business Intelligence and data visualization
-   Data exploration in Looker
-   KPI visualization
-   Selection of measures and dimensions
-   Date filtering and data pivoting
-   Line, bar, column, and single-value visualizations
-   Dashboard creation and organization
-   Sales performance analysis

------------------------------------------------------------------------

## Project Information

  Attribute             Value
  --------------------- ----------------------------------------
  Project name          Business Insights
  Platform              Looker Enterprise
  Explore environment   TheLook-GCDA
  Main Explore          Order Items
  Analysis period       2022
  Project category      Business Intelligence & Data Analytics
  Status                Completed
  

------------------------------------------------------------------------
## 📄 Project Documentation
* [View Full Looker Business Insights Report (PDF)](Business-Insights-Looker.pdf)

## Repository Assets

-   `README.md` --- Project documentation.
-   `images/` --- \[Add the dashboard screenshot here, if included in
    the repository.\]
