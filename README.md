# PPA-FINAL-GROUP

### Executive Summary

Philadelphia has a rapidly aging housing stock, with many properties dating back over 100 years. Every year, the Department of Licenses & Inspections (L&I) labels hundreds of buildings as Unsafe, Imminently Dangerous, or Hazardous. By then, repairs are more expensive, neighbors and tenants are at risk, and some buildings end up being demolished. Today, L&I mostly reacts to complaints, so it usually finds these buildings after they have already become dangerous.

Creating an early warning system for L&I could help them inspect high-risk buildings earlier and connect owners to repair programs before the building becomes dangerous. Our model is the first step of such an early warning system, as it predicts which properties with recent code violations are likely to be labeled Unsafe, Imminently Dangerous, or Hazardous in the next 2 years. 

We began with choosing different time periods for training and testing. For training, the model learns from violations that happened in 2020-2021 to predict which buildings became unsafe in 2022-2023. For testing, we used violations from 2022-2023 to predict which building became unsafe in 2024-2025. We then checked the predictions against what really happened. We built property based data and only use "unsafe" properties that already have violation histories to predict which ones are likely to become unsafe in 2 years. Our final model includes variables such as properties' violation history, building characteristics from OPA data, neighborhood characteristics from ACS, proximity to crime, and property value. 

For our final model, the AUC in the training is about 0.68 and 0.7 in the testing. The violation history gives a training AUC of 0.676, but adding other variables only raised it to 0.678. Because only 1.6% buildings became unsafe, we needed a low threshold. For the housing program, we prioritize individual owners because the city budget is limited and we assume companies are more likely to be able to afford repairs. Therefore, we choose 0.015 threshold for individual owners and a higher threshold (0.05) for companies. With these thresholds, the model catches 45% of unsafe buildings. Because false positives are high, this model should be used to offer help through repair assistance programs, not to fine property owners.

### explaination

We also checked how well the model works for company-owned properties only. On this group, the model performs worse than on all properties: the test AUC is 0.68, compared with 0.71 for the full test set. At a threshold of 0.05, sensitivity is 17.5% and specificity is 92%.6.

Because of this, our separate threshold for company-owned properties is a policy choice rather than a result of the model working better for this group. We used a higher threshold (0.05) for company-owned properties and a lower threshold (0.015) for other properties because we believe the City should focus its limited support on individual homeowners, who are less likely to have the resources to fix their buildings on their own. Companies are still flagged when their predicted risk is high.

### equity

Although race is not a variable in our model, its results differ sharply between majority-Black census tracts and other tracts. In the test period, properties in majority-Black tracts were somewhat more likely to become unsafe (1.6% compared with 1.0%), but they were flagged about twice as often (30% compared with 15%). As a result, the false positive rate is twice as high in majority-Black tracts: 30% of properties there that did not become unsafe were still flagged, compared with 15% elsewhere. At the same time, the model catches more of the properties that do become unsafe in majority-Black tracts (sensitivity of 53% compared with 33%).

This gap appears even without race in the model, because variables such as vacancy, neighborhood, and past violations are closely linked to where Black residents live and to where L&I has historically focused its inspections.

Who wins and who loses depends on how the City uses the list. If being flagged leads to fines or stricter enforcement, owners in majority-Black neighborhoods would carry twice the burden of false alarms. If being flagged leads to support, such as outreach and referrals to home repair programs, these neighborhoods would receive more help, and the main risk would instead be that unsafe buildings in other areas, such as Northeast Philadelphia, are more likely to be missed. For this reason, we recommend that the model be used only to direct support, not enforcement, and that the City check these error rates by neighborhood every year.

### Limitations

First, our data reflects enforcement, not actual building conditions. Only 1,255 properties (train and test combined) became Unsafe, Imminently Dangerous, or Hazardous, about 1 to 1.5% of all properties, so the model has few positive cases to learn from. In addition, violations are only recorded when an inspector visits, often after a complaint. Areas with more complaints or inspections may look more at risk than they really are, and the model can repeat this pattern.

Second, our model only covers properties already known to L&I. We only include properties with at least one violation in the two years before the cutoff. Many buildings are designated unsafe on their first inspection and have no earlier record, so our model cannot flag a building that has never been inspected.

Third, some of our data has smaller issues. OPA building characteristics reflect conditions at the time the data was retrieved, not the conditions at the cutoff date we chose. Company ownership is based on the owner's name, so some owners may be misclassified. We also grouped neighborhoods using the number of unsafe cases in the training data, which may make the cross-validated AUC slightly optimistic, although the test results are not affected.

Finally, our model produces many false positives. Under our two-threshold rule, we catch almost half of the buildings that became unsafe in the test period and specificity is only about 76%, so the City would end up inspecting many buildings that are not actually unsafe. For this reason, we recommend that a high-risk score lead to support, such as an outreach visit or a referral to a home repair program, rather than fines. This is especially important for individual homeowners, who are flagged more often under our rule.
