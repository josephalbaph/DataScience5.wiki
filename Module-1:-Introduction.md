## Learning Objectives
- Supervised and Unsupervised Learning
- Importance of Unsupervised Learning
- Why Unsupervised Learning?
- Applications of Unsupervised Learning
- Unsupervised Learning Use Cases
## Supervised Learning

If you have some previous Machine Learning knowledge, you might be working with datasets that have both input variables and target variables (labels for the data). Whether you need to predict the survival rate of a person in Titanic Dataset where Survival Rate was already given or predict the House Price according to house characteristics where the house prices were provided.

The algorithms that work on such datasets are known as __Supervised Learning Algorithms__.

It is called supervised learning because the process of an algorithm learning from the training dataset can be thought of as a teacher supervising the learning process. We know the correct answers, the algorithm iteratively makes predictions on the training data and is corrected by the teacher. Learning stops when the algorithm achieves an acceptable level of performance.

## Unsupervised Learning

Unsupervised learning is where you have unlabeled data (or no target variable) in the dataset.

The goal of Unsupervised Learning Algorithms is to __find some structure in the dataset__.

These are called unsupervised learning because unlike supervised learning, there are no correct answers and there is no teacher. Algorithms are left to their own to discover and present the interesting structure in the data.

__Unsupervised Learning = Learning without labels__

![image](https://user-images.githubusercontent.com/65155038/156923608-405c1e00-b51c-4087-bac8-766115396476.png)

On the left(a classification problem), we can see the distinction between the data points clearly. They are either blue circles or red crosses. These are the labels of the data. Supervised Learning will be used in this case.

On the right, all the data points look alike. Unsupervised Learning will be used in this case. Finding some structure in this data might look like creating 2 groups shown by the red circles.

## Importance of Unsupervised Learning

In the real world, most of the data is available in an unstructured format. Hence, it becomes extremely difficult to draw insights from them. 

Unsupervised Learning helps to draw similarities between the data and separate them into groups having unique labels. In this way, the unstructured data can be converted into a structured format.

Due to this cognitive power to draw insights, deduce patterns from the data, and learn from those, unsupervised learning is often compared to human intelligence.

## Why Unsupervised Learning?
- Annotating(Labelling) large datasets is very costly and hence we can label only a few examples manually. Example: Speech Recognition
- There may be cases where we don’t know how many/what classes is the data divided into. Example: Data Mining
- We may want to use clustering(grouping) to gain some insight into the structure of the data before designing a classifier.
## Applications of Unsupervised Learning
- __Market Segmentation__

Market segmentation is the practice of dividing consumers into groups based on shared needs, desires, and preferences. Using these categories, a business can adjust its product lines and marketing techniques to appeal to each group more eﬀectively by addressing their specific needs.

Eg. A vehicle manufacturer that sells a luxury, higher end car brand would likely target an audience that has a higher income.

![image](https://user-images.githubusercontent.com/65155038/156923744-fd6baebf-34a7-455f-bf77-b6981b37c9f6.png)

- __Social Network Analysis(SNA)__

SNA is the mapping and measuring of relationships between people, groups, organizations, computers, URLs, and other connected entities.

Eg. Social Network Sites like Facebook use SNA to identify and recommend potential friends based on friends-of-friends.

![image](https://user-images.githubusercontent.com/65155038/156923768-274ab760-c14e-4049-b6bb-dc0e411c8647.png)

- __Astronomical Data Analysis__

“A simple visualization of a complicated data makes the science behind it seem obvious.” Unsupervised learning techniques help in clustering the galaxies based on certain characteristics.

![image](https://user-images.githubusercontent.com/65155038/156923795-7c0f52e0-6c66-48ff-a40b-e09b4231837b.png)

## Unsupervised Learning Use Cases

Unsupervised learning is broadly used for 2 things in Machine Learning:

1. __Clustering__ - deals with finding a structure in a collection of unlabeled data.
2. __Dimensionality Reduction__ - techniques that reduce the number of input variables in a dataset.

![image](https://user-images.githubusercontent.com/65155038/156923844-8b2b4c48-fff4-4b7b-8e2d-20a0abffd1e5.png)

