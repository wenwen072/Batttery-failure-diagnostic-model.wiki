Support Vector Machine (SVM) is one of the most employed algorithms to classification problems, specifically in time-series data (Susto et al., 2018). SVM algorithm relies on the making of linear decision boundaries based on the calculation using ‘vector’, which is the outermost point of one class in a training dataset and maximises the margin of separation of those vectors (Boser et al., 1992). SVM is less compute-intensive compared with other classification algorithms due to only using several points – those are the ‘vectors’ – instead of using all points in the class (Susto et al., 2018).

However, one requirement of the SVM is that the data needs to be linearly separable to make the algorithm performs well. Thus, an approach called ‘kernel’ is used to project the dataset to the higher dimensional space to make the linear boundaries possible (Cortes and Vapnik, 1995).

Due to the complexity of the time-series data, this essay will use four different kernels to compare the SVM algorithm performance which are Gaussian Radial Basis (non-linear), Polynomial (non-linear), sigmoid (non-linear), and linear kernels. Furthermore, the SVM algorithm in this analysis also compares the performance of using three different principal component numbers got from the dimensionality reduction process.

REFERENCES

Susto, G.A., Cenedese, A., Terzi, M., 2018. Chapter 9 - Time-Series Classification Methods: Review and Applications to Power Systems Data, in: Big Data Application in Power Systems. Elsevier, pp. 189–190. https://doi.org/10.1016/B978-0-12-811968-6.00009-7

Boser, B.E., Guyon, I.M., Vapnik, V.N., 1992. A training algorithm for optimal margin classifiers, in: Proceedings of the Fifth Annual Workshop on Computational Learning Theory, COLT ’92. Association for Computing Machinery, Pittsburgh, Pennsylvania, USA, pp. 144–152. https://doi.org/10.1145/130385.130401

Cortes, C., Vapnik, V., 1995. Support-Vector Networks. Kluwer Acad. Publ., Machine Learning 20, 273–297. https://doi.org/10.1007/BF00994018