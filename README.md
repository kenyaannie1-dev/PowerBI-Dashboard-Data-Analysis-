# KwikDrop Last-Mile Delivery Performance Report (January-June 2026)

<p align="center">
  <img src="header_image.jpg" alt="KwikDrop Executive Dashboard Overview" width="100%" />
</p>

## Performance Overview
KwikDrop dispatched **6,500 orders** between January and June 2026 and delivered **79.3%** of them. The company earned **₦23.79 million** in delivery fees, while **₦6.38 million** was lost through **1,347 undelivered orders**. Although order volume grew by **60%**—from 840 orders in January to 1,347 in June—delivery performance did not improve at the same pace.

<p align="center">
  <img src="Home-Page.png" alt="KwikDrop Route, Payment & Fleet Breakdown" width="100%" />
</p>

### Key Bottlenecks Identified
* **Route Delays (Mainland to Island):** Recorded the highest failure rate at **23.3%** and the slowest average delivery time at **128 minutes**, despite generating the highest revenue (**₦9.69 million**, or **41%** of total delivery fees). Evening dispatches on this route failed **35.7%** of the time, and cross-bridge deliveries took more than twice as long as deliveries within the same side of Lagos.
* **Payment Method Risk:** **Transfer on Delivery** was the most used payment option (**40.3%** of orders), yet it failed **27.9%** of the time—more than double the failure rate for prepaid orders (**13.3%**). Network or transfer problems alone caused **11.3%** of Transfer on Delivery failures. In total, **65.3%** of orders were paid on delivery.
* **Fleet Performance Gap:** In-house riders delivered orders in an average of **82.4 minutes**, compared with **92.1 minutes** for 3PL riders. In-house riders also received higher customer ratings (**4.24/5** vs. **3.57/5**) and completed more deliveries successfully (**80.5%** vs. **77.8%**). Slow deliveries taking over 100 minutes averaged only **2.87 stars**.
* **Primary Failure Drivers:** Customer unavailability was the leading cause of failed deliveries (**551 orders**), followed by network or transfer issues, returns, and merchant cancellations.
  
<p align="center">
  <img src="More-Insights.png" alt="KwikDrop Route, Payment & Fleet Breakdown" width="100%" />
</p>

GET CLEAR VIEW ON PowerBI Service: [Click Here](https://app.powerbi.com/groups/me/reports/1289884b-0f02-4b7a-9cd4-5af774a901f3?ctid=658ff2a5-c8f2-4462-9dd0-c58a3c37df89&pbi_source=linkShare)

## Recommendations
* **Prioritise the Mainland to Island Route:** Confirm orders before dispatch, reduce evening cross-bridge deliveries, and evaluate an Island micro-hub.
* **Encourage Prepayment:** Offer small incentives or discounts for prepaid orders to cut payment-related failures.
* **Set 3PL Service Standards:** Enforce minimum delivery-time and customer-rating benchmarks for 3PL partners.
* **Automate Customer Notifications:** Send automated arrival alerts to reduce failed attempts caused by customer unavailability.
Acting on these areas would help KwikDrop reduce failed deliveries, recover lost revenue, improve customer experience, and strengthen merchant retention.

## Data Cleaning and Preparation
The dataset was cleaned and prepared in Power Query. The CSV file was loaded and renamed `Deliveries`. Appropriate data types were applied to order date, dispatch time, delivery time, delivery fee, and customer rating. All 6,500 Order IDs were checked and confirmed to be unique. Text fields were reviewed for inconsistent spelling, extra spaces, and incorrect casing. Blank delivery-time and customer-rating values for undelivered orders were retained rather than replaced with zero, to avoid distorting average calculations.

## Tools Used
* **Power Query:** Data loading, cleaning, and transformation
* **DAX:** Calculation of performance measures
* **Power BI Desktop:** Data modelling, analysis, and visualisation

