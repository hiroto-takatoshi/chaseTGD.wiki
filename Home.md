A data-exchange situation is to let the source and target databases satisfy some given TGDs, where TGDs are in the form of:

![](https://user-images.githubusercontent.com/11675824/29396932-042cf238-8356-11e7-99d0-db72d433a3f0.png)

The star sign in the formula indicates the update policy, which means that if something is deleted on the other side, the tuple with the star sign is supposed to be deleted as well. This part is yet to implement in the code.

Our rule is set to allow local insertions and deletions at the source and view at the same time. For either source and view, there are three kinds of tuples: local-inserted, local-deleted, and staged (similar to the concept in git). The source and target are offline by default. At some certain time, we order a sync event. We generate an image = staged + inserted - deleted for both source and view. We then loop the propagation on either directions, operating on the new image of source and view, until no more new tuples are generated(to avoid generating endless null values, we would stop to generate new right hand side tuples if the left hand side contains only nulls and no constants).  After the chase process to generate possible new tuples, we compare the modified image to the previous local image. Those inserted locally shall not be eliminated after the propagation from the other side. Also those deleted locally shall not be derived from the other side either. 

![](https://user-images.githubusercontent.com/11675824/29397143-43ea94a6-8357-11e7-9b19-78f27d3cba8e.png)

Those two conditions create the conflict, and user would be informed to solve this, and the modifications will not be settled. If there isn't any conflict, the images will be staged into the view and source, the set of local-inserted and local-deleted would be cleaned.

A chase process tries to find out as much matching patterns as possible. To meet this goal, we may possibly need thoroughly go through the whole database. The chase is supposed to compute **universal solutions**, which is the most general solution over all, considering the example below. The capitalized cells are nulls, others constant. The J tuples are more general than J1 and J2. Nevertheless, the J tuples can find a homomorphism to any solution Ji.

![](https://user-images.githubusercontent.com/11675824/29440280-6713ae20-83fe-11e7-8847-0f6335c866d9.png)

![](https://user-images.githubusercontent.com/11675824/29440285-718153d0-83fe-11e7-97a6-ba7752cab67d.png)

![](https://user-images.githubusercontent.com/11675824/29440291-79c7475c-83fe-11e7-9144-349e12409cdc.png)

The chase procedure is equivalent to performing a datalog query. Datalog is an inferring language which calculates query results online, not offline. Theoretically, performing a datalog query produces the same universal solutions. However, the original datalog language does not support the existential quantifier, which is indispensable in our problem. There are various extensions to solve this problem, however they are rather complicated or lack certain details to help our understanding. The implementation of datalog is also chase-like, so we implement the chase anyway. The below picture shows the TGD with star sign in its equivalent datalog expression.

![](https://user-images.githubusercontent.com/11675824/29441764-75b0bde2-8408-11e7-9830-47bea8287c4d.png)

To perform the chase process, we naively go through the entire images on both sides. For a possible **"firing condition"**　on the left hand side, we first check if there is already some satisfying pattern on the right hand side. The condition would be: fully satisfied, where we do not need to insert anything; none satisfied, where we need to insert every atom following the right hand side of the TGD, either copy something from the left or insert a new labelled null value; partially satisfied, then we just insert missing tuples, however we need to sync the labels of the null values on existing atoms and none existing ones. The whole time complexity is polynomial O(n^(alpha+beta)). Also in order to prevent endless updating regarding null values, when a tuple consists nothing but nulls, we would stop using it to fire new empty tuples.

![](https://user-images.githubusercontent.com/11675824/29397493-85ce7f2a-8359-11e7-99e4-cb720752d105.png)

The data structure is intuitive. A good example is given in the code. To compile the code, use g++ option -std=c++11 since some new language features are used. 

Further goal of the study is to find out whether there is a direct way to judge whether a local update is safe, while checking as few staged tuples as possible (since the size might be rather large). If it's not 100% safe, we shall give a certainty, which would be helpful in production cases.

For the reference, check out the original CDSS paper and the introductive paper on chase:

[1] Collaborative data sharing via update exchange and provenance. Grigoris Karvounarakis et al 2013.

[2] Data exchange: semantics and query answering. Fagin et al 2005.