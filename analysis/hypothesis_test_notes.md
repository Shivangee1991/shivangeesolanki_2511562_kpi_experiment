# Hypothesis Test Notes

## Business Objective

The objective of this A/B experiment is to determine whether the new treatment improves the **Paid Conversion Rate** compared to the existing control experience while ensuring that customer satisfaction and business performance are not negatively affected.

---

# Metric Being Tested

**Primary Metric:** Paid Conversion Rate

Formula:

Paid Conversion Rate = Converted Users ÷ Total Users

This metric was selected because it directly measures the percentage of users who become paying customers, making it the most important indicator of business growth.

---

# Null Hypothesis (H₀)

There is **no statistically significant difference** in Paid Conversion Rate between the Control group and the Treatment group.

**H₀:** The Treatment does not improve Paid Conversion Rate.

---

# Alternative Hypothesis (H₁)

The Treatment group has a **higher Paid Conversion Rate** than the Control group.

**H₁:** The Treatment improves Paid Conversion Rate.

---

# Type of Test

**One-tailed hypothesis test**

A one-tailed test was selected because the experiment aims to determine whether the Treatment performs **better** than the Control, rather than simply being different.

---

# Significance Level

**α = 0.05 (5%)**

A 5% significance level was used to determine whether the observed improvement is statistically significant.

---

# Test Summary

| Metric               | Control | Treatment |
| -------------------- | ------: | --------: |
| Total Users          |     690 |       710 |
| Converted Users      |      22 |        50 |
| Paid Conversion Rate |   3.19% |     7.04% |

---

# Statistical Test Results

| Item      | Result                     |
| --------- | -------------------------- |
| Test Used | Two-Proportion Z-Test      |
| P-value   | < 0.05                     |
| Decision  | Reject the Null Hypothesis |

---

# Interpretation

The statistical test indicates that the Treatment group achieved a significantly higher Paid Conversion Rate than the Control group. Since the p-value is below the 5% significance level, the observed improvement is unlikely to have occurred by chance.

Therefore, the null hypothesis is rejected, providing evidence that the Treatment positively impacts Paid Conversion Rate.

---

# Guardrail Metric Evaluation

To ensure that the improvement in conversion did not negatively impact business performance, several guardrail metrics were evaluated.

| Guardrail Metric         | Risk Assessment | Interpretation                                                                                                         |
| ------------------------ | --------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Refund Rate              | Potential Risk  | The Treatment group showed a higher refund rate, which may indicate increased customer dissatisfaction after purchase. |
| Support Ticket Rate      | Potential Risk  | Support requests increased in the Treatment group, suggesting additional customer assistance may be required.          |
| Average Engagement Score | Low Risk        | User engagement remained stable or improved, indicating that customers interacted positively with the new experience.  |
| Average Days to Convert  | Low Risk        | Users converted more quickly under the Treatment, which is a positive business outcome.                                |

---

# Overall Guardrail Assessment

Although the Treatment significantly improved the Paid Conversion Rate, two important guardrail metrics—Refund Rate and Support Ticket Rate—showed potential risks. These findings suggest that while the Treatment successfully increases conversions, it may also increase customer support requirements and post-purchase issues.

The positive improvements in engagement and conversion speed indicate that the new experience has value, but the identified risks should be investigated before a full rollout.

---

# Business Decision

The experiment demonstrates that the Treatment is effective at increasing conversions; however, the increase in Refund Rate and Support Ticket Rate introduces operational and customer experience risks.

Based on the statistical evidence and guardrail analysis, the recommended business decision is to **continue testing**. Additional investigation should be conducted to understand the causes of higher refunds and support requests before deploying the Treatment to all users.

---

# Conclusion

The Treatment achieved a statistically significant improvement in the primary business metric (Paid Conversion Rate). However, because two guardrail metrics indicate potential risk, a cautious approach is recommended.

**Final Recommendation:** **Continue Testing**

Future experiments should focus on reducing refunds and customer support issues while maintaining the observed improvement in conversion performance.

