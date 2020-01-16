Welcome to the Battery-failure-diagnostic-model wiki!

The basic principle for this analysis is to do the classification learning algorithms to classify and predict the profile of battery usage that might lead to failure. This project extracts and uses one-hour period telemetry measurement for a year before the events of battery failure as the timeframe to avoid high compute-intensive calculation while maintaining the result’s robustness (Svoboda et al., 2007). Furthermore, the analysis is focusing to only one type of battery, and one type of symptom to narrowing down the analysis and classification of usage profile as different type of batteries may have different measurement’s profile (for instance, the voltage decay) for the same symptom of failure (Laidig and Wurst, 1994). The result of this first process is a list of the failed and passed batteries product IMEI.

Next process is the data cleansing involving the process of the removal of duplicate values, interpreting the occurrence of the battery failure, and handling with NAs. Furthermore, due to the different occurrence of battery failure in time, this analysis shifts and normalise the timeframe in purpose to make all selected batteries observations are in the same timeframe. Finally, this analysis assigns the different labels to the passed and failed batteries for the classification learning process.

For the learning process, this project uses the Method of State of Charge (SOC), which is calculated using the voltage telemetry measurements (Murnane and Ghazel, 2017). In time-series data, classification analysis needs to convert the timeframe into dimensions or variables. For this analysis, the dimensions for one-year data extraction are 8760, and these are so large compared to the number of observations (215 observations) and may affect the classification performance. Thus, this study reduces the dimensions of the data by PCA (Principal Component Analysis) dimensionality reduction method. Then, this analysis uses three different classification machine learning algorithms, and those are Random Forest (RF), Support Vector Machine (SVM) and Gradient Boosting (GB) algorithm using reduced dimensions data with a different number of principal components.

The performance of the three different classification algorithms (RF, SVM, and GB) are compared of their respective accuracy, TPR (True Positive Rate or Precision) and FPR (False Positive Rate) to get the best algorithm and approach for this particular case of time-series data. Finally, based on the result of classification, this study analyses the result and suggests the best approach and improvement for further work to increase the robustness of the analysis.

REFERENCES

Svoboda, V. et al. (2007) ‘Operating conditions of batteries in off-grid renewable energy systems’, Solar Energy, 81(11), pp. 1409–1425. doi: 10.1016/j.solener.2006.12.009.

Laidig, M.R., Wurst, J.W. (1994). Technology implementation of stationary battery failure prediction - IEEE Conference Publication. Proc. 9th Annu. Battery Conf. Appl. Adv. https://doi.org/10.1109/BCAA.1994.283594

Murnane, M., Ghazel, A. (2017). A Closer Look at State of Charge ( SOC ) and State of Health ( SOH ) Estimation Techniques for Batteries. Conf. Proc.

