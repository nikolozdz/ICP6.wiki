# **ICP 6 - Clustering, Kmeans, scaling and PCA**

## **In this ICP I had to cluster data using Kmeans algorithm and PCA with scaling & not scaling.**
## [Code for this task](https://github.com/nikolozdz/ICP6/blob/master/Source/Kmeans.py)


***


## **Cleaning up Data**

### First we might have NaN values in the data and we need to handle those. Initial data Null Count below.
![](https://github.com/nikolozdz/ICP6/blob/master/Documentation/with%20Nulls.png?raw=true)

### After this I cleaned null values. Proof Below.
![](https://github.com/nikolozdz/ICP6/blob/master/Documentation/WITHOUT%20Nulls.png?raw=true)


***


## **Kmeans algorithm with scaled and not scaled dat**a.

### Kmeans without scaled data
![](https://github.com/nikolozdz/ICP6/blob/master/Documentation/Kmeans%20with%20NOT%20scaled%20Data.png?raw=true)

### Plot below - Elbow Method
![](https://github.com/nikolozdz/ICP6/blob/master/Documentation/Elbow%20method%20with%20NOT%20scaled%20Data.png?raw=true)

### After this I applied scaler to data which slightly improved results. plot and results below.
![](https://github.com/nikolozdz/ICP6/blob/master/Documentation/Elbow%20method%20with%20scaled%20data.png?raw=true)


***


## **PCA algorithm with Scaled and not scaled data**

### In this task I used PCA algorithm for dimensionality reduction. First I used not scaled data. Results with the elbow method below.
![](https://github.com/nikolozdz/ICP6/blob/master/Documentation/Elbow%20method%20PCA%20%20NOT%20scaled%20data.png?raw=true)

### Then I used scaled Data for the Same algorithm which gave slightly better results. Results below.
![](https://github.com/nikolozdz/ICP6/blob/master/Documentation/Elbow%20method%20PCA%20%20NOT%20scaled%20data.png?raw=true)


# **Summary **

### Clustering is very important to divide data with similar groups. Kmeans helps us to do that and the elbow method helps us to determine number of clusters, as shown in the plots we can easily choose elbow points to cluster the data. 


