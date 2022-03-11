CGAL provides the [Minkowski sum](https://github.com/Scrawk/CGALDotNet/blob/master/CGALDotNet/Polygons/PolygonMinkowski.cs) on polygons and polygons with holes. The Minkowski sum is used to create navigation areas for path finding.

This is provided through the PolygonMinkowski class of which a static instance can be used as follows.

```
//Create two polygon to test with.
var poly = new Polygon2<EEK>(points);

//One polygon needs to be the shape for the sum.
//A simple circle is best.
var shape = PolygonFactory<EEK>.CreateCircle(0.5, 16);

//Get the instance object.
var instance = PolygonMinkowski<EEK>.Instance;

//If you know the input is good then checking 
//can be disabled which can increase perform.
//instance.CheckInput = false;

//Create the Minkowski sum polygon.
var sum =  instance.Sum(poly, shape);

```
A decomposition strategy can also be provided.

```
var decom = MINKOWSKI_DECOMPOSITION.TRIANGULATION;

var sum =  instance.Sum(decom, poly, shape);

```

Below is a image of the Minkowski sum of a polygon with holes and a circle polygon for the shape.

![MinkowskiSum](https://github.com/Scrawk/CGALDotNet/blob/master/Media/MinkowskiSum.png)

