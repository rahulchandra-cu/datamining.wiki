# Week2 - Data Understanding 

## Data Objects, Attributes, Statistics 
* Data Objects & Attributes 
* Data Statistics 
* Data visualization 
* Data Similarity 


### Dataset
* A collection of data Objects 
* Each is described by a number of attributes 

### Attribute Types 
* Categorical 
  * Nominal - Finite Number (potential Value)
  * Binary  -  Yes/No
  * Ordinal - Finite and Ordered .. Rank 

* Numeric 
  * Discrete - Salary, time or date information 
  * Continuous 
  * Interval-scale or ratio-scaled (true zero)
 
[Ratio-scaled from www.scribbr.com](https://www.scribbr.com/statistics/ratio-data/#:~:text=A%20ratio%20scale%20is%20a,the%20variable%20you%20are%20measuring.)

### Data Statistics 
* Number of Objects, Number of attributes 
* Distribution of each attribute's values 
  * Categorical: % of each value 
  * Numeric: central tendency, dispersion 
* Comparison across attributes and dataset

#### Central Tendency 
* Mean - Average 
* Median  - Sort and take middle
* Mode  - Most Frequent value 
* Midrange - (Max - Min)/2

##### Central tendency relation
* Positive Skew -  Mode > Median > Mean
* Symmetrical Distribution - Mean = Median = Mode 
* Negative Skew - Mode < Median < Mean

[Skewness & Central Tendency](https://online.stat.psu.edu/stat200/lesson/2/2.2/2.2.4/2.2.4.1)


#### Dispersion 
* How much a distribution is stretched or squeezed 
 * Range : max - min 
 * Quartiles: Q1 (25%), Q3 (75%)
 * IQR (interquartile range): Q3 - Q1 
 * Variance 
 * Standard deviation 

### Data Visualization 
* Exploration vs explanation.
* Automation, interaction, efficiency & effectiveness

#### Type of Viz.
* Box
 * Q1,Q2, Q3 , IQR 
 * Whiskers 
   * Min, Max
   * 1.5 x IQR 
 * Outliers 
* Histogram 
 * Bars of different height 
 * X: Sub-range (bin grouping)
 * Y: frequency (bar height)
* Quantile Plot 
  * X: percent
  * Y: quantile 
* Quantile-Quantile (Q-Q) plot 
  * compare two attribute 
* Scatter Plot 

### Data Understanding 

##### Object similarity/Dissimilarity
* Object Matrix 
 * n object x p attributes 

* Dissimilarity Matrix
 * n objects x n objects 

###### Nominal Attributes 
Similarity 
* s = 1 if x == y, otherwise s = 0.
Dissimilarity 
* d = 1 if x <> y, otherwise d = 0.
Customized : color : white is similar to sliver than red. 

###### Binary Attributes (Y or N)
* Symmetric - Hamming distance [Hamming Distance From geeksforgeeks](https://www.geeksforgeeks.org/concepts-of-hamming-distance/)

    d(i,j) = (r+s)/(q+r+s+t)
* Asymmetric
  d(i,j) = (r+s)/(q+r+s)
* Jaccard coefficient  -  [Wiki Jaccard_index](https://en.wikipedia.org/wiki/Jaccard_index)
sim(i,j) = q/(q+r+s) = 1 -d(i,j) 
 
###### Ordinal Attributes Similarity 
* Map to Rank 
* Map to [0,1]

###### Numeric Distance 
* Usually measured by distance
* Minkowski distance ( 1_p norm) . p = 1 Manhattan distance,  P = 2 Euclidean Distance 
  [ Minkowski Wiki](https://en.wikipedia.org/wiki/Minkowski_distance#:~:text=The%20Minkowski%20distance%20or%20Minkowski,the%20German%20mathematician%20Hermann%20Minkowski.)

###### Text Based : Cosine Similarity [Cosine-similarity Wiki](https://www.geeksforgeeks.org/cosine-similarity/)
   * Frequency of word Occurrence 
   *  High dimensional, sparse
   *  Angular Similarity.

###### Sequential Data, Time series
   * Euclidean distance  [Euclidean_distance wiki](https://en.wikipedia.org/wiki/Euclidean_distance)
   * Dynamic time warping [Dynamic_time_warping Wiki](https://en.wikipedia.org/wiki/Dynamic_time_warping)
   * Minimum jump cost [Minimum cost Geeksforgeeks ](https://www.geeksforgeeks.org/minimum-cost-to-reach-end-of-array-array-when-a-maximum-jump-of-k-index-is-allowed/)

* Weighted sum across attributes 
  * Attribute selection, correlated attributes, normalization.

 
 
### Real World example 

* Dense, continuous data: Euclidean, Manhattan
* Asymmetric attributes: ignore the null/null cases 
* Sparse data: cosine similarity, Jaccard similarity
* Subset : seasonal patterns, subgroups to learn


### Case Study 
* Size
* Statistics 
* Visualization 
* Similarity/Dissimilarity 
* Weighted Distance Calculation.










  

 

















