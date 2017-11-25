Welcome to the alien-pineapple wiki!

Note that the name is not indicative of the content of this repo. It has been randomly generated.


![Visualized graph clustering](https://openi.nlm.nih.gov/imgs/512/80/2542420/PMC2542420_pcbi.1000190.g004.png)

## Research
|Paper|Key takeaways|
|----|----|
|A comparative analysis of community detection algorithms on artificial networks|Examples of testing procedure on artificial benchmarks|
|A new genetic algorithm for community detection|Locus based adjacency decoding, benchmark results, implemented|
|Agglomerative genetic algorithm for clustering in social networks|Nonstandard GA approach, builds up clusters, assumptions made about edge weights related to social similarity. Simple I[c] cluster representation|
|Algorithms for graph partitioning on the planted partition model|Explanation of the NP-Hardness of graph partitioning, which is directly related to graph clustering|
|An impossibility theorem for clustering|no single approach will yield the best results for any clustering task|
|Benchmark graphs for testing community detection algorithms|LFR benchmark paper|
|Community detection algorithms: a comparative analysis| Experiments and approaches to emmulate|

## Approach
The intention of this project is to compare existing and potentially new GA approaches to the GC (Graph Clustering) problem. 

A number of candidate algorithms have been selected. They will be run on a set of real-world networks, and synthetic networks following generation schemes well examined in existing literature. 

For the purpose of this paper, datasets are limited to undirected, unweighted networks. All these measures are simply extendable in the future by using non-symmetric adjacency or weight matrices.

### Real world networks
|Graph|Nodes|Edges|Source|
|--|--|--|--|
|Karate||||
|Dolphins||||
|Football||||
|Polbooks||||
|Polblogs||||
|Citation||||

### Synthetic Generators
|Name|Description|Main Citation|
|--|--|--|
