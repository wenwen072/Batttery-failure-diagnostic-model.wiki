In a classification problem using time-series data, the time-dependent observations are converted into the dimensions. Therefore, the number of dimension in this study is enormous with the total of 8760 dimensions. One problem that may arise is the curse of dimensionality, where the lack of concept of locality in the more sparsely populated samples in a high dimension space training dataset leads to weak performance classifier due to high variance and high bias (Susto et al., 2018). Hence, this analysis reduces the dimension while maintaining the variance to be captured as much as it could using dimensionality reduction method.

In a multivariate analysis, PCA (Principal Component Analysis) is one of the most powerful techniques for dimensionality reduction and feature extraction (Jolliffe, 2002).  The number of principal components determines the portion of the data variance that has been captured by the reduced dimension. As the goal of PCA is to reduce the dimensions to increase the classification algorithm performance, the number of principal components must be lower than the number of observations. Thus, using function prcomp in R for this analysis, the number of principal components are in a range of 1 to 215. 

REFERENCES

Susto, G.A., Cenedese, A., Terzi, M., 2018. Chapter 9 - Time-Series Classification Methods: Review and Applications to Power Systems Data, in: Big Data Application in Power Systems. Elsevier, pp. 189–190. https://doi.org/10.1016/B978-0-12-811968-6.00009-7

