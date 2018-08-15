# CSG Best Practices
While Constructive Solid Geometry may be easy to understand and use, there are several important considerations to take into account while designing a level. They are common mistakes that can potentially lead to a very high polygon count and extremely slow rebuilds.

# Additive Brushes Cut Holes
When two additive brushes intersect each other, the interior polygons are removed. For example, imagine a floor with several boxes placed on it. Every box touching the floor will cause a square to be cut out of the floor. This results in a lot of additional polygons, also called "heavy splitting", to represent the holes in the floor.

# NoCSG