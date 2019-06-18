### Adjacency Search

![Figure](https://github.com/SCOREC/pumipic-data/blob/master/search_edgecase.png)

Particle path is red line and end point is red sphere. When the triangle 1 is checked for intersection, it won’t find any since particle path coincides with the bottom edge.

Commonly used method is to increase the tolerance to stretch the edge so that the intersection will be detected on edge between triangles 1 and 2. But that will be a problem since the next adjacent element 2 won’t find particle path to intersect with any of its edges, unless its lower vertex is moved downward by the amount of the increased tolerance. Moving vertex would be complicated.

Another method is to perturb the particles’ initial position towards the triangle 1. This is in place, but not tested yet. But there is no difference between this approach and the one that increases tolerance. This is obvious from the fact that the perturbed particle’s path (blue dotted line) will find intersection with an edge between triangle 1 and 2, leading to search in triangle 2.

It seems the only way is to have barycentric coordinate based old method of search when the line-triangle intersection fails.