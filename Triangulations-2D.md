
CGAL provides a number of 2D triangulations that can be constructed incrementally. The types of triangulations are as follows.

- TRIANGULATION
- DELAUNAY
- CONSTRAINED
- CONSTRAINED_DELAUNAY

A triangulation can be constructed as follows.

```

//Create the points for the  triangulation.
var points = Point2d.RandomPoints(0, 10, new Box2f(-10, 10));

//Create the triangulation.
var tri = new Triangulation2<EIK>(points);

//Insert a point.
tri.Insert(new Point2d(1,1));

```


