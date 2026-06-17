# Manual Review Cases
## D2C Customer Churn Capstone — Part 2

These 10 customers have ambiguous segment assignments where
the automated RFM logic does not tell the full story.

---

### Case 1 — High Spender with Recent Complaint
**Customer:** Check your segments.csv for a Champions segment customer
with ticket_count_90d >= 2 and negative_ticket_rate >= 0.5  
**Ambiguity:** High RFM score suggests Champion, but recent negative
support experience is a strong churn signal  
**Decision:** Keep in Champions but flag for priority support follow-up
before sending any campaign. Resolve complaint first.

---

### Case 2 — Loyal Customer with Zero Web Activity
**Customer:** Loyal Customers segment with sessions_30d = 0
and last_visit_days_ago > 25  
**Ambiguity:** Order history says loyal, but complete web disengagement
suggests they may have moved to a competitor  
**Decision:** Move to At-Risk. Send re-engagement email with
personalised product recommendation immediately.

---

### Case 3 — Dormant Customer with High Historical Spend
**Customer:** Dormant segment with monetary_180d > ₹3,000  
**Ambiguity:** Currently dormant but was a high-value customer.
Standard dormant treatment (suppress after 30 days) would lose
a potentially recoverable high-value customer  
**Decision:** Give one extra touch — personal outreach via call/chat
before suppressing. Higher ROI justifies extra effort.

---

### Case 4 — New Customer with Immediate Return
**Customer:** New Customers segment with return_rate = 1.0  
**Ambiguity:** Recently acquired but returned their only order.
Onboarding sequence may be wasted spend  
**Decision:** Pause onboarding sequence. Send a survey to understand
why they returned. Address product issue before next campaign.

---

### Case 5 — Discount Sensitive with Rising Frequency
**Customer:** Discount Sensitive segment with frequency_180d >= 4  
**Ambiguity:** High discount dependency but also increasing purchase
frequency — could be transitioning to genuine loyal customer  
**Decision:** Test reducing discount gradually. If they continue
buying at lower discount, graduate them to Loyal Customers segment.

---

### Case 6 — At-Risk Customer with High Web Activity
**Customer:** At-Risk segment with sessions_30d >= 8
and abandoned_carts_30d >= 3  
**Ambiguity:** Not ordering recently but still browsing and adding
to cart — strong purchase intent signal  
**Decision:** Trigger cart abandonment campaign immediately with
free shipping offer. High conversion probability.

---

### Case 7 — Occasional Buyer with Loyalty Tier
**Customer:** Occasional Buyers segment with loyalty_tier = Platinum  
**Ambiguity:** Platinum loyalty tier suggests high engagement history
but current RFM shows occasional buying pattern  
**Decision:** Investigate if they shifted spend to another category.
Send personalised category recommendation. Do not treat as low priority.

---

### Case 8 — Champion with High Return Rate
**Customer:** Champions segment with return_rate >= 0.4  
**Ambiguity:** High RFM score but returns 40%+ of orders — net revenue
contribution is lower than RFM suggests  
**Decision:** Investigate return reasons. If product fit issue, connect
with product team. Do not offer more discounts — address root cause.

---

### Case 9 — Dormant Customer Who Opened Recent Emails
**Customer:** Dormant segment with email_opens_30d >= 3  
**Ambiguity:** Classified as dormant based on orders and visits,
but actively opening marketing emails — still brand aware  
**Decision:** Send a stronger call-to-action email with a
time-limited offer. Higher recovery chance than typical dormant.

---

### Case 10 — No Orders, High Web Activity
**Customer:** Any segment with frequency_180d = 0
but sessions_30d >= 5 and cart_adds_30d >= 2  
**Ambiguity:** Never ordered but actively browsing and adding to cart.
Classic consideration-stage customer  
**Decision:** Trigger first-purchase incentive — small discount or
free shipping. High conversion potential if nudged correctly.