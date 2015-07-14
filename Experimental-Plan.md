#Experimental Plan
##Part 1: Implementing Basic algorithms (Label propagation algorithm, block coordinate descent algorithm, and multiplicative algorithm)
1.1	Implement the data structure of tripartite graph, reading a tripartite graph, construct the tripartite graph in memory

1.2	Implement the first naïve algorithm, Label propagation in Algorithm 3

1.3	Test the correctness of implementation of Algorithm 3 using toy example

1.4	Implement the block coordinate descent algorithm in Algorithm 2

1.5	Test the correctness of implementation of Algorithm 2 using toy example

1.6	Implement the multiplicative algorithm 1

1.7	Test the correctness of implementation of Algorithm 1 using toy example

##Part 2: Test the basic algorithms

2.1	Get familiar with the given data

2.2	Run the node centrality code; select the top 5%\10% nodes with highest centrality score from V_a, V_b, V_c and the mixture of V_a, V_b, and V_c nodes.

2.3	Use the nodes selected from 2.2 as labeled nodes, run the baseline label propagation algorithm (The GRF algorithm), considering the tripartite graph as a general graph. Note that here we have four different settings: (1) only top 5%/10% V_a labeled nodes (2) only top 5%/10% V_b labeled nodes; (3) only top 5%\10% V_c labeled nodes; and (4) top 5%/10% nodes selected from V_a, V_b, and V_c

2.4	Use the nodes selected from 2.2 as labeled nodes, run the implemented Algorithm 3

2.5	Use the node selected from 2.2 as labeled nodes, run the implemented Algorithm 2

2.6	Use the node selected from 2.2 as labeled nodes, run the implemented Algorithm 1

2.7	Compare the results of 2.3, 2.4, 2.5 and 2.6 in terms of accuracy.
