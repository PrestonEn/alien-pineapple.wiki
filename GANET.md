## GANET

### Description
GA-NET is one of the most widely cited genetic approaches to the community detection problem. The author proposed a global quality measure, called _community score_, for use as the fitness function. The individuals are represented using the locus adjacency structure described on the **representations** page of this wiki. The primary benefit of the representation is the number of communities can be more efficaciously discovered at initialization, allowing the removal of a starting number of clusters parameter. The concept of _individual safety_ is formalized as the condition that no operation can be performed on an individual such that it creates an invalid partition. 

###