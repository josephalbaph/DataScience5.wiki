# Clustering
## Learning Objectives
- A Use Case 
- What is Clustering?
- Applications of Clustering
- Overview of Clustering Techniques
## Clustering - A Use Case

Let’s assume we start a business to sell some services to people.

Business goes well and we have about 10,000 customers in our database within a few months. We want to keep our customers and also increase our revenue per customer. So we plan to oﬀer a deal to the customers in our database. We have two options:

- Oﬀer same deal to all customers
- Prepare customer-specific deals

![image](https://user-images.githubusercontent.com/65155038/156923906-630ba25f-288e-4ce5-9ab1-21ac2260fe6c.png)

First option is straightforward.

“10% oﬀ on all services” deal would do the job. However, it is less eﬃcient and less profitable compared to customer-specific deals.

Furthermore, customer-specific deals are likely to be more appealing to customers.

- Some customers prefer a discount on a single item while others prefer a buy-one-get-one-free kind of deal.
- Some customers buy service A on the weekends while some others buy it on monday mornings.

We can list many more different options depending on business size and number of customers.

We decide to prepare customer-specific deals.

Next step is to decide what kind of deals to oﬀer. We cannot just create a diﬀerent deal for each customer. That is simply not manageable.

__A wise option could be detecting customers with similar interests or purchasing behavior and group them.__ The criteria for grouping can be customer preferences, tastes, interests, customer-service combinations and so on.

It is extremely difficult to group customers manually. Then we ask machine learning for help. The task of grouping similar customers is called __clustering__.

## Clustering - Divide and Rule

A more formal definition from Wikipedia:

Cluster analysis or clustering is the task of grouping a set of objects in such a way that objects in the same group (called a cluster) are more similar (in some sense) to each other than to those in other groups (clusters).

Objects in our use case are customers.

## Clustering

Clustering can be considered the most important unsupervised learning problem.It deals with finding a structure in a collection of unlabelled data.

A loose definition of clustering could be __“the process of organizing objects into groups whose members are similar in some way”__ . A cluster is therefore a collection of objects which are “similar” between them and are “dissimilar” to the objects belonging to other clusters.

PS. Clustering is just one type of Unsupervised Learning Algorithms. There exist many more.

![image](https://user-images.githubusercontent.com/65155038/156924044-64ec5842-1711-41bf-a2da-fe3662f946be.png)

## Applications of Clustering

Clustering is used in almost all the fields.

- Clustering helps marketers improve their customer base and work on the target areas. It helps group people (according to different criteria such as willingness, purchasing power etc.) based on their similarity in many ways related to the product under consideration.

- Clustering helps in identification of groups of houses on the basis of their value, type and geographical locations.

- Clustering is used to study earthquake. Based on the areas hit by an earthquake in a region, clustering can help analyse the next probable location where earthquake can occur.

There are many more applications of clustering, such as document clustering and social network analysis. These applications are relevant in nearly every industry, making clustering a valuable skill for professionals working with data in any field.

Here’s a detailed list of applications. Take your time to explore it: ​[https://en.wikipedia.org/wiki/Cluster_analysis#Applications](https://en.wikipedia.org/wiki/Cluster_analysis#Applications)

## Overview of Clustering Techniques

You can perform clustering using many different approaches—so many, in fact, that there are entire categories of clustering algorithms. Each of these categories has its own unique strengths and weaknesses. This means that certain clustering algorithms will result in more natural cluster assignments depending on the input data.

Selecting an appropriate clustering algorithm for your dataset is often difficult due to the number of choices available. Some important factors that affect this decision include:

- characteristics of the clusters,
- features of the dataset,
- number of outliers,
- number of data objects.

## Overview of Clustering Techniques

You’ll explore how these factors help determine which approach is most appropriate by looking at some popular categories/sub-categories of clustering algorithms:

- Partitional clustering
- Hierarchical clustering
- Density-based clustering

## Partitional Clustering

Partitional clustering divides data objects into non-overlapping groups. In other words, __no object can be a member of more than one cluster, and every cluster must have at least one object__.

These techniques __require the user to specify the number of clusters__, indicated by the variable __k__. Many partitional clustering algorithms work through an iterative process to assign subsets of data points into k clusters. Two examples of partitional clustering algorithms are __k-means__ and __k-medoids__.

These algorithms are both __non-deterministic__, meaning they could produce different results from two separate runs even if the runs were based on the same input.

![image](https://user-images.githubusercontent.com/65155038/156924275-b1eee49a-b468-4e86-9a3c-36958e6dad21.png)

Partitional clustering methods have several strengths:
- They work well when __clusters have a spherical shape__.
- They’re __scalable__ with respect to algorithm complexity.

They also have several weaknesses:

- They’re __not well suited for clusters with complex shapes and different sizes__ .
- They __break down__ when used with __clusters of different densities__ .

## Hierarchical Clustering

Hierarchical clustering determines cluster assignments by building a hierarchy. This is implemented by either a bottom-up or a top-down approach:

- __Agglomerative clustering__ is the bottom-up approach. It merges the two points that are the most similar until all points have been merged into a single cluster.

- __Divisive clustering__ is the top-down approach. It starts with all points as one cluster and splits the least similar clusters at each step until only single data points remain.

![image](https://user-images.githubusercontent.com/65155038/156924383-a23bd375-7009-4efe-bd03-1a560d756988.png)

These methods produce a tree-based hierarchy of points called a __dendrogram__. Similar to partitional clustering, in hierarchical clustering the __number of clusters (k) is often predetermined by the user__ . Clusters are assigned by cutting the dendrogram at a specified depth that results in k groups of smaller dendrograms.

Unlike many partitional clustering techniques, hierarchical clustering is a __deterministic process__, meaning cluster assignments won’t change when you run an algorithm twice on the same input data.

The strengths of hierarchical clustering methods include the following:

- They often __reveal the finer details about the relationships__ between data objects.
- They provide an __interpretable dendrogram__ .

The weaknesses of hierarchical clustering methods include the following:

- They’re __computationally expensive__ with respect to algorithm complexity.
- They’re sensitive to __noise__ and __outliers__ .

## Density-Based Clustering

Density-based clustering determines cluster assignments __based on the density of data points in a region__ . Clusters are assigned where there are high densities of data points separated by low-density regions.

Unlike the other clustering categories, this approach __doesn’t require the user to specify the number of clusters__ . Instead, there is a __distance-based parameter that acts as a tunable threshold__ . This threshold determines how close points must be to be considered a cluster member.

Examples of density-based clustering algorithms include Density-Based Spatial Clustering of Applications with Noise, or __DBSCAN__, and Ordering Points To Identify the Clustering Structure, or __OPTICS__ .

![image](https://user-images.githubusercontent.com/65155038/156924603-2feeeea0-605f-4513-a308-48f8be9f3e5b.png)

The strengths of density-based clustering methods include the following:
- They excel at identifying clusters of __nonspherical shapes__ .
- They’re resistant to __outliers__ .

The weaknesses of density-based clustering methods include the following:
- They aren’t well suited for clustering in __high-dimensional spaces__ .
- They have trouble identifying clusters of __varying densities__ .

## Types of Clustering Algorithms

![image](https://user-images.githubusercontent.com/65155038/156924675-fa2054ef-02af-4f2c-9476-afea3c39e6e9.png)

## Types of Clustering Algorithms - an alternative categorisation

![image](https://user-images.githubusercontent.com/65155038/156924688-9f75c9b9-7ace-427e-a862-fca2acf04ce7.png)

# Clustering Algorithms: Hierarchical Clustering
## Learning Objectives
- Hierarchical Clustering & Dendrogram
- Divisive and Agglomerative methods
- Linkages in Clustering
- Steps to perform Hierarchical Clustering (Agglomerative)
- Choosing the Number of Clusters in Hierarchical Clustering
## Hierarchical Clustering & Dendrogram

[![image](https://user-images.githubusercontent.com/65155038/156925784-ef4e97b9-d1ec-4438-b3b3-9110b2de136e.png)](https://youtu.be/ijUMKMC4f9I)

## Hierarchical Clustering

Hierarchical clustering involves creating clusters that have a predetermined ordering from top to bottom. For example, all files and folders on the hard disk are organized in a hierarchy. There are two types of hierarchical clustering, Divisive and Agglomerative.

![image](https://user-images.githubusercontent.com/65155038/156927267-9d899c37-e0f8-49c3-b421-64e2fc148921.png)

## Divisive method

Divisive hierarchical clustering or top-down clustering method works by starting with 1 cluster containing the entire data set and then partitioning the cluster to two least similar clusters.

We proceed recursively on each cluster until there is one cluster for each observation.

There is evidence that divisive algorithms produce more accurate hierarchies than agglomerative algorithms in some circumstances but is conceptually more complex.

## Agglomerative method

Agglomerative clustering or bottom-up clustering method starts with each observation as its own cluster.

Then, compute the similarity (e.g., distance) between each of the clusters and join the two most similar clusters.

Finally, repeat steps 2 and 3 until there is only a single cluster left.

## Linkages in Clustering

Before any clustering is performed, it is required to determine the proximity matrix containing the distance between each point using a distance function. Then, the matrix is updated to display the distance between each cluster.

__In simple words, we need to define what “close” means.__

The distance itself or the measurement unit can be Euclidean or Manhattan distance.

There are a variety of possible metrics to set how the distance between each cluster is measured, but we will list the 4 most popular here: single-linkage, complete-linkage, average-linkage, and centroid-linkage.

## Single-Linkage

Single-linkage (nearest neighbour) is the shortest distance between a pair of observations in two clusters. For example, the distance between clusters “r” and “s” to the left is equal to the length of the arrow between their two closest points.

![image](https://user-images.githubusercontent.com/65155038/156927827-ae74eb43-78e4-47ba-846e-1d12eaad8d65.png)

It can sometimes produce clusters where observations in different clusters are closer together than to observations within their own clusters. These clusters can appear spread-out.

## Complete Linkage

Complete-linkage (farthest neighbour) is where distance is measured between the farthest pair of observations in two clusters. For example, the distance between clusters “r” and “s” to the left is equal to the length of the arrow between their two furthest points.

![image](https://user-images.githubusercontent.com/65155038/156927858-6c12413d-cb09-4bed-b8a1-a3e51cf6b4b5.png)

This method usually produces tighter clusters than single-linkage, but these tight clusters can end up very close together. Along with average-linkage, it is one of the more popular distance metrics.

## Average Linkage

Average-linkage is where the distance between each pair of observations in each cluster are added up and divided by the number of pairs to get an average inter-cluster distance. For example, the distance between clusters “r” and “s” to the left is equal to the average length each arrow between connecting the points of one cluster to the other.

![image](https://user-images.githubusercontent.com/65155038/156927895-2d108709-e5e6-4fb9-a00b-707bb647ec22.png)

Average-linkage and complete-linkage are the two most popular distance metrics in hierarchical clustering.

## Centroid-Linkage

Centroid-linkage is the distance between the centroids of two clusters.

As the centroids move with new observations, it is possible that the smaller clusters are more similar to the new larger cluster than to their individual clusters causing an inversion in the dendrogram. This problem doesn’t arise in the other linkage methods because the clusters being merged will always be more similar to themselves than to the new larger cluster.

![image](https://user-images.githubusercontent.com/65155038/156927944-e2ad10bd-a57c-40b4-8768-6858f243a467.png)

## Hierarchical Clustering

[![Hierarchical Clustering](https://user-images.githubusercontent.com/65155038/156928123-3cb6a170-7e90-47b9-be92-7f83ee871474.png)](https://youtu.be/7xHsRkOdVwo)

## Steps to perform Hierarchical Clustering (Agglomerative)
At the start, treat each data point as one cluster. Therefore, the number of clusters at the start will be K, while K is an integer representing the number of data points.
Form a cluster by joining the two closest data points resulting in K-1 clusters.
Form more clusters by joining the two closest clusters resulting in K-2 clusters.
Repeat the above three steps until one big cluster is formed.
Once single cluster is formed, dendrograms are used to divide into multiple clusters depending upon the problem.
Choosing the Number of Clusters in Hierarchical Clustering
To get the number of clusters for hierarchical clustering, we make use of an awesome concept called a Dendrogram.
A dendrogram is a tree-like diagram that records the sequences of merges or splits.
Taking an example of the following data points:
The dendrograms for our data points will look something like below.
We can clearly visualize the steps of hierarchical clustering.
More the distance of the vertical lines in the dendrogram, more the distance between those clusters.
Once one big cluster is formed, the longest vertical distance without any horizontal line passing through it is selected and a horizontal line is drawn through it. The number of vertical lines this newly created horizontal line passes is equal to number of clusters. Take a look at the following plot:
Here, the no. of clusters = 2 since the red line is passing through 2 points
Basically the horizontal line is a threshold, which defines the minimum distance required to be a separate cluster. If we draw a line further down, the threshold required to be a new cluster will be decreased and more clusters will be formed as can be seen in the image below:
The horizontal line passes through four vertical lines resulting in four clusters: cluster of points 6,7,8 and 10, cluster of points 3,2,4 and points 9 and 5 will be treated as single point clusters.
Notebooks
Introduction to Hierarchical Clustering: ​
Types of Hierarchical Clustering Algorithms: ​​