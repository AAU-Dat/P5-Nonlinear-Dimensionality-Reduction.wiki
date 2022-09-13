_"One way to solve the problems of high dimensions is to first reduce the dimensionality of the data to a manageable size, keeping as much of the original information as possible and then feed the reduced-dimensional data into a pattern recognition system. In this situation, dimensionality reduction process becomes the preprocessing stage of the pattern recognition system."_

**Purpose:** Factor analysis aims to reduce dimensionality of data by correlating the variables into a lower number of underlying variables called factors, where each variable supplies part of the weight of the factor.

**Main Ideas:** Determining interrelationships between items in the data, by looking at the variance and covariance and partitioning the variance into two types of variance: common and unique. Next the factors are extracted, and finally rotation to obtain a simple data organization.

Common variance is variance shared between a set of items, and thus highly correlated items will share more variance.  
Unique variance is any other variance and is further divided into _error_ variance and _specific_ variance.

Factor extraction can be done through for example Principal Components Analysis (PCA) ([@sebastianbot6969](https://github.com/sebastianbot6969)) or Principal Factor Analysis (PFA).

## Sources
Dimensionality Reduction Using Factor Analysis by Khosla, Nitin  
[A practical introduction to exploratory Factor Analysis](https://stats.oarc.ucla.edu/spss/seminars/introduction-to-factor-analysis/a-practical-introduction-to-factor-analysis/)  
[Confirmatory Factor Analysis (CFA)](https://stats.oarc.ucla.edu/r/seminars/rcfa/)  
[Intro guide to Factor Analysis (python)](https://medium.com/@hongwy1128/intro-guide-to-factor-analysis-python-84dd0b0fd729)
