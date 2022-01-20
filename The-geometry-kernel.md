
CGAL provides a number of kernels depending on the level of precision needed. The exact representation the kernel uses can vary but CGALDotNet provides 5 premade kernels. The kernels are as follows.

EIK

This is the lowest level of precision offered and stands for exact predicates inexact construction kernel. Internally this representation uses double precision and offers the fastest computation at the cost of finite precision. 

EEK

This is generally the recommended kernel to use and offers variable precision through MP_Float. This representation can vary the number of bytes used to represent multi-precision floating point values. This is a trade off in memory and performance but is optimized to use a double representation when multi-precision is not actually needed to represent the number.

EEK_SQRT2, EEK_KTH_ROOT, EEK_ROOT_OF

While the EEK kernel offers variable precision it can not represent infinite numbers like the square root of two. These last 3 kernels support algorithms requiring roots. These kernel are only needed for certain algorithm's like those using circular geometry. As such they are not implemented for all algorithms and may throw a exception if a objects is created with one of these kernels when it is not supported. 


If unsure if a kernel is supported when creating a object you can use the TryCreate function. EEK is implemented for all algorithms and objects while EIK is implemented for the majority of algorithms and object.

```
Polygon2<EEK> polygon;

if(Polygon2.TryCreate<EEK>(out polygon))
{
   //The polygons was created with the EEK kernel.
}
else
{
   //The polygon could not be created with this kernel.
}
```
 
Objects also offer a function to convert from one kernel to the other.

```
//Convert EEK polygon to a EIK polygon.
var eik_polygon = eek_polygon.Convert<EIK>();
```

For more information see CGALs page on [number types\(https://doc.cgal.org/latest/Number_types/index.html.)

 

