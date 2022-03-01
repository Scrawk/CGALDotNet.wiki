This page refers to the objects found in the polygon namespace.

Polygons are a core feature of cgal many was of constructing them are poroveide.

A number factory methods are provided.

//create a box polygon from the min max box values.
var box = PolygonFactory<EIK>.CreateFromBox(-1, 1);

//create a polygon 
var circle = PolygonFactory<EIK>.CreateCirclepoint2d.Zero, 4, 16);

For most of the algorithms in cgal the polygon has to meet certain requirements. These generally the the polygon is simple and counter clock wise. If this is not the case the algorithm may crash cgal. These values can be checked and are cached. 

if(poly.IsSimple && poly.IsCCW)
{
    //do something 
}
