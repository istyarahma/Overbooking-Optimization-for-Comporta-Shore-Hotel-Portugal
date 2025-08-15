# From No-Show to Know-Show: Overbooking Optimization for Comporta Shore Hotel, Comporta, Portugal
---
## A. Business Problem Understanding

### 1. Context

Comporta Shore Hotel is a five-star hotel located in Comporta, Portugal — a prime vacation spot offering exotic beaches and close proximity to Lisbon (only 1 hour away).
To prepare for the summer high season, the hotel plans to implement an **overbooking strategy**. By leveraging a machine learning–based booking cancellation prediction model, the hotel can estimate the likelihood of each reservation being canceled. This enables precise overbooking strategies and minimizes guest conflicts during peak periods.
The Marketing Department has prepared relevant data, which can be used as independent variables for predicting cancellations.

**Target Variable:**

* `0`: Not Canceled
* `1`: Canceled

---

### 2. Problem Statement

Before initiating predictive modeling, Comporta Shore Hotel could not optimize its overbooking strategy.
Historically, it relied on a **waiting list system**, which proved unreliable because:

* Guests often booked alternative hotels by the time they were contacted.
* Many guests deliberately booked multiple accommodations to secure the best price.

As a result, the hotel tended to assume all guests would arrive, only to face last-minute cancellations on check-in day.
This led to **lost revenue opportunities** for rooms that could have been resold.

---

### 3. Goals

* **Develop** a machine learning classification model to predict reservation cancellations.
* **Enable** the hotel to apply an effective overbooking strategy confidently.
* **Identify** key determinants of cancellations to support targeted customer engagement strategies.

---

### 4. Analytical Approach

* Identify patterns that distinguish likely cancellations from non-cancellations.
* Build and evaluate classification models to predict cancellation probability.
* Use insights from feature importance to guide customer retention strategies.

---

### 5. Metric Evaluation

#### Current Strategies Without Machine Learning:

**a. Assume All Customers Will Cancel**

* **Impact:** Overbooking excessively → High **False Positives (FP)** (guests predicted to cancel but still arrive).
* **Consequences:**

  * Compensation: 180 EUR
  * Relocation: 30 EUR
  * Future discount: 100 EUR
  * Reputation management: 3000 EUR
  * **Total Retention Cost:** \~3310 EUR per incident

Although lost revenue risk is low, **financial and reputational costs** are high.

**b. Assume All Customers Will Not Cancel**

* **Impact:** No overbooking → High **False Negatives (FN)** (guests predicted to show up but cancel).
* **Consequences:** Lost revenue opportunity due to sudden vacant rooms.

  * Mitigation: Waiting list (unreliable) or last-minute discount (150 EUR).

---

### 6. Key Insight for Metric Selection

* Retention cost (3310 EUR) ≫ Customer acquisition cost (150 EUR).
* In high season, acquisition cost is low due to high market demand.
* **Conclusion:** False Positives are more costly → Prioritize **precision** over recall.
* **Chosen Evaluation Metric:** **F0.5 Score** (precision-focused).

