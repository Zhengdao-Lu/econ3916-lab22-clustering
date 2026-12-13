# econ3916-lab22-clustering
Clustering Economies with K-Means
Objective
I wanted to see how countries group together based on different development indicators and how closely those groups match the World Bank's income classifications.
Methodology
- I downloaded 10 World Bank development indicators and kept 209 countries after removing aggregates and countries with too much missing data.
- I filled missing values with the median of each indicator, including 18.2% of the Gini index values.
- I standardized all 10 indicators and fitted K-Means with K = 4, which produced clusters of 53, 11, 51 and 94 countries.
- I compared K values from 2 to 10 using the elbow method and silhouette scores.
- I used PCA to visualize the clusters in two dimensions, which explained 54.8% of the total variance.
- I compared the clusters with the World Bank's income groups.
- I asked AI to write a function that selects K based on the highest silhouette score and checked its results against my original calculations.
Key Findings
K = 2 had the highest silhouette score of 0.2729, compared to 0.2065 for K = 4. The elbow plot didn't show a clear point where four clusters would be the best choice. Even with K = 2, the relatively low silhouette score suggests that the groups overlap.

The clusters generally followed the World Bank's income classifications, although there were some differences. For example, cluster 3 included 27 high-income economies and 50 upper-middle-income economies. Of those 27 high-income economies, 15 had at least one missing value replaced with the median, which may have influenced their cluster assignments.

The AI-generated function matched all my original silhouette scores in the first round, with a 0% difference for every score. It selected K = 2 for the full range and K = 4 when I excluded K = 2. When I increased the number of starts to 10, the best K for the second range changed from 4 to 5. This made me more cautious about choosing the number of clusters based on a single run.
