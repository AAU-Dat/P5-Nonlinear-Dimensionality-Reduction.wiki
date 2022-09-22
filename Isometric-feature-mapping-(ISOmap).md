
# Attention - All of this is a note for myself
`This section is a whole mumbo jumbo of sentences. I have just put it here to the sake of doing it. Order shall be restored until Friday 8:00`

This paper is king >> https://lvdmaaten.github.io/publications/papers/TR_Dimensionality_Reduction_Review_2009.pdf

Strong paper about MDS + ISOmap >> https://arxiv.org/pdf/2009.08136.pdf

Original paper about ISOmap >> https://wearables.cc.gatech.edu/paper_of_week/isomap.pdf



## Motivation
data is inherently low-dimensional.

manifold- it is a low dimensional object that is embedded into a higher dimensional space.

extrinsic is what it is. intrinsic is what we need to an optimal representation of the data.

Disortion. You can't flatten a sphere without distorting it. We are only interested in local neighborhoods.

manifold 

## Intuition





locally you can describe the manifold by local maps that are low dimensional euclidian spaces, but globally you need to glue all these maps to get the images.


Manifold 

Estimate the geodesic distances between the points, then we can find the embedding the of that points in the 2-dimensional that realizes these kind of distances.

Algo:
Build kNN graph on the data. We choose a small k. We should not introduce shortcuts that don't exist in the manifold.


Use the shortest path distance on this graph.
We go along the manifold.

We compute the Euclidean distance on the manifold.
Edges are the euclidean coordinates. in the ambient space. Compute local space in the ambient space, but it coincides with the geodesic distance.

*how do i know which dimensional space it is?*

Theoretical guarantees:
Nice -> manifold that can be put into a flat space that does not need to have a strong curvature.  
Basically Isomap is like MDS. It has a quirk: the geodesic distance.


The **geodesic distance / curvilinear distance** is the length of the shortest path between two points on the possibly curvy manifold.

A **manifold** is a `topological space`. A topological space is a geometrical space in which neighboring points exist.

A manifold is a topological space that

A **continuous function** is a function 



### Concepts you might not understand

manifold
geodesic distance
pair-wise Euclidean distance
convex and concave manifold
Kernel function
isometric manifold. Euclidean space
Intrinsic dimension
Ambient space operations that coincide with Manifold space.
How MDS works


## Algorithm

## Mathematic notation

We need to embed high-dimensional data $\{x_{i}\}^{n}_{i=1}$ into the  loewr dimensional embedded data $\{y_{i}\}^{n}_{i=1}$ , where $n$ is the number of data points. 

When we refer to input and output dimensions we say that $x_{i} \in \mathbf{R^{d}}$ and $y_{i} \in \mathbf{R^{p}}$ respectively, where  the embedded space $p \leq d$ 

Our input data $X$ is noted as $\mathbf{R^{d \times n}}$ ; i.e. $X := [ x_{1},...x_{n} ]$



Can we find a space in the Euclidean space $d$?

Abstract space. $\Phi : \mathbf{X} ->$ which can map to the euclidian one.

Metric embedding problem.
 




## Why ISOmap is not the best
more info in the papers







