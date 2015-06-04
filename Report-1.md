         Tripartite Graph Clustering for Dynamic Sentiment Analysis on Social Media

The problem definition:
Divide a tripartite graph into k(k=2 or 3) clusters.

The offline framework: 
What we’ve known: to treat the tripartite graphs as three different bipartite graphs, the adjacent matrix of the bipartite graphs; the user-user relations; the sentiment lexicon of features.

What we want: the matrixes represent the probability that the i-th feature/user/tweet belongs to the j-th cluster; the matrixes represent in what degree a cluster of users/tweets related to a certain cluster of features.

The advantage of the framework: it takes the dependence between features and users into consideration, as well as the user-user social relation.

The framework:
 
The first three terms means the difference between the bipartite graphs we’ve known and the result we get by using the temporal probability matrixes; the next term means the difference between the sentiment lexicon we’ve known and the temporal Sf we get; the last term means difference between the user-user relations and what we expect using the clustering of users (we assume here that the friends are more likely in the same cluster).

The algorithm:
1>	Use Largrangian multiplier, and try to get the min of Largrangian function.
2>	Every time update the matrixes by the rules in Orthogonal nonnegative matrix t-factorizations for clustering until the matrixes converge.
3>	Easy to find that the time complexity is rk(nl+ml+nm+m^2), but it will be improved since the matrix multiplication has a better time complexity.

The online framework: 

Two naïve algorithm: 1> update the matrixes whenever new data is added.(not effective enough)
                  2> update the matrixes in a certain time period.(not precise enough)

The common sense: 1> the sentiment of vocabulary change slowly
                 2>a single user seldom change his opinion during a short period
How can we do better: by using the time-accumulated data(produced by aggregating the power of a time-decaying factor times the past data) instead of a static sentiment lexicon and adding a constraint between the temporal sentiment and the time-accumulated sentiment, we achieve a more precise answer.

The framework:
 

The algorithm: basically the same as the offline algorithm
