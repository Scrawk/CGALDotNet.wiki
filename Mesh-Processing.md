CGAL offers a number of functions to process meshes. They are separated into helper classes as follows.

A example of how to use these helper class is as follows.

```

//Create the mesh.
var mesh = new Polyhedron3<EIK>(points, indices);

//Get a instance to the processing helperr class.
//Use the same kernel type (ie EIK)
var instance = MeshProcessingOrientation<EIK>.Instance;

//Perform the op you want.
instance.ReverseFaceOrientations(mesh);

```

A list of the helper classes and their functions is as follows.

[MeshProcessingBoolean](https://github.com/Scrawk/CGALDotNet/blob/master/CGALDotNet/Processing/MeshProcessingBoolean.cs)

* Union
* Difference
* Intersection

[MeshProcessingConnections](https://github.com/Scrawk/CGALDotNet/blob/master/CGALDotNet/Processing/MeshProcessingConnections.cs)

* UnconnectedComponents
* ConnectedFaces
* SplitUnconnectedComponents
* KeepLargeComponents
* KeepLargestComponents

[MeshProcessingFeatures](https://github.com/Scrawk/CGALDotNet/blob/master/CGALDotNet/Processing/MeshProcessingFeatures.cs)

* DetectSharpEdges
* EdgeLengthMinMaxAvg
* FaceAreaMinMaxAvg
* SharpEdgesSegmentation

[MeshProcessingLocate](https://github.com/Scrawk/CGALDotNet/blob/master/CGALDotNet/Processing/MeshProcessingLocate.cs)

* RandomLocationOnMesh
* LocateFace
* ClosestFace

[MeshProcessingMeshing](https://github.com/Scrawk/CGALDotNet/blob/master/CGALDotNet/Processing/MeshProcessingMeshing.cs)

* Extrude
* Fair
* Refine
* IsotropicRemeshing
* RandomPerturbation
* SmoothMeshByAngle
* SplitLongEdges
* TriangulateFace
* TriangulateFaces

[MeshProcessingOrientation](https://github.com/Scrawk/CGALDotNet/blob/master/CGALDotNet/Processing/MeshProcessingOrientation.cs)

* DoesBoundAVolume
* IsOutwardOriented
* Orient
* OrientToBoundAVolume
* ReverseFaceOrientations

[MeshProcessingRepair](https://github.com/Scrawk/CGALDotNet/blob/master/CGALDotNet/Processing/MeshProcessingRepair.cs)

* DegenerateEdgeCount
* DegenerateTriangleCount
* NeedleTriangleCount
* NonManifoldVertexCount
* RepairPolygonSoup
* StitchBoundaryCycles
* StitchBorders
* RemoveIsolatedVertices

[MeshProcessingSlicer](https://github.com/Scrawk/CGALDotNet/blob/master/CGALDotNet/Processing/MeshProcessingSlicer.cs)

* Slice

Below is a image of the slicer applied to the bunny mesh.

![slicer](https://github.com/Scrawk/CGALDotNet/blob/master/Media/slicedBunnys.png)

Below is image of a mesh being remeshed with the isotropic mesher.

![remesh](https://github.com/Scrawk/CGALDotNet/blob/master/Media/Remesh.png)




