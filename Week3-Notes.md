# Data Preprocessing 



## Data Quality Issues and Causes 

**No good data no good data mining**

### Potential Issues with Data
* Missing Data
* Errors 
* Inconsistency 
* Availability 

### Preparing data for the mining process
* Data cleaning 
* Integration 
* Transformation 
* Reduction 

## Data Quality 
* Relevance 
* Accessibility 
* Interpretability 
* Reliability 
* Timeliness 
* Accuracy 
* Consistency  (Multiple Data point and Sources)
* Precision 
* Granularity - Spacial or Temporal 
* Completeness 

## Issues in Real-world Data
* Incomplete - Missing Values, Missing attributes 
* Noisy - Imprecision, errors, outliers (age = -10)
* Inconsistent  - age vs birthday, rating scale

## Causes of Data Issues 
* Data collection/transmission/processing 
* Human, hardware and Software 
 * Limitation, errors, multiple sources 
* Changes over time
 * Updates survey, new sensing capabilities. 

## Data Cleaning 
1. Incomplete : Remove or fill in missing value 
1. Noisy : Smooth noisy data, identify/remove errors/outlier 
1. Inconsistency

### Incomplete Data
* Remove objects/attributes 
* Manually fill in missing values 
* Automated Methods
  * Global Constants, attribute mean, class mean
  * Estimated Value: regression, kNN,  probabilistic

### Noisy Data
* Regression 
 * Fit data with regression functions
 * E.g. linear, polynomial, logistic
* Clustering 
 * Group data into clusters 
 * Detect and remove outliers 

### Inconsistency
* Semantic-based Checking 
 * Metadata, attribute relationships (like DoB and Age)
* Data understanding 
 * Statistical analysis, visualization (scatter plot to identify)

## Data Integration 
* Combines data from multiple sources 
* Entity Identification
* Redundant data 

## Correlation Analysis 
* Numerical Attributes : Correlation coefficient (Positive Correlatio r>0 , No Correlation r =0, Negative correlation r<0)
* Nominal Attributes : chi-square test 
* Does correlation imply Causality ? (Do Not) 
 
## Data Transformation 
* Smoothing -Noisy Data and reduction
* Aggregation (Cities => states) (n to 1)
* Generalization: (1 to 1) 
* Normalization: feature scaling 
* Discretization (Continuous to Interval)
* Attribute construction  

### Normalization 
* Rescaling (Min-max normalization).  [min, max] to [min', max']
* Mean normalization 
* Standardization (z-score normalization)

### Discretization 
* Continuous -> Interval 
* Split or merge 
* Supervised or  unsupervised : class labels 
    * Unsupervised : 
       * Binning and histogram - equal width, equal frequency 
       * Clustering analysis 
       * Intuitive partitioning 
    * Supervised : Pre-determined class labels 
       * Entropy-based interval splitting (lower entropy means "purer" class interval 
       * X2 analysis-based interval merging ( lower X2 value means class is independent of interval)

### Data Reduction 
* Attribute Selection 
    * Forward Selection - Keep adding more informative attributes 
    * Backward elimination - Keep removing less informative attributes
    * Feature Engineering - Domain Knowledge, decision tree induction 
* Dimensionality/ Numerosity Reduction
   * Dimensionality
     * Principle Component Analysis (PCA) 
     * Wavelet Transformation 
       * Linear signal processing, multi-resolution 
       * Store a small fraction of the strongest wavelet coefficients 
   * Numerosity
      * Parametric methods
      * Non-Parametric methods
* Sampling 
  * Random Sampling with replacement 
  * Random Sampling without replacement 
  * Cluster sampling 
  * Stratified Sampling 

* Aggregation 
* Histogram 
* Clustering 

       

     
       
 
















