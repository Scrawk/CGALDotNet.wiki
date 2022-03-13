
CGAL provides a number of 3D triangulations that can be constructed incrementally. The types of triangulations are as follows.

- [TRIANGULATION](https://github.com/Scrawk/CGALDotNet/blob/master/CGALDotNet/Triangulations/Triangulation3.cs)
- [DELAUNAY](https://github.com/Scrawk/CGALDotNet/blob/master/CGALDotNet/Triangulations/DelaunayTriangulation3.cs)

A triangulation can be constructed as follows.

```

//Create the points for the  triangulation.
var points = Point3d.RandomPoints(0, 10, new Box3f(-10, 10));

//Create the triangulation.
var tri = new Triangulation3<EIK>(points);

//Insert a point.
tri.Insert(new Point3d(1,1));

//Print some info about the triangulation.
tri.Print();

```

Elements of the triangulation can be recovered as follows.

```

//Get the points.
var points = new Point3d[tri.VertexCount];
tri.GetPoints(points, points.Length);

//Get the triangle indices where the index is a points index in trianglation.
var indices = new int[tri.TriangleCount];
tri.GetIndices(indices, indices.Length);

//Get the triangles a shapes.
var triangles = new Triangle2d[tri.TriangleCount];
tri.GetTriangles(triangles, triangles.Length);

```
The vertex and face objects can also be retrieved and contain more information.

```

var vertices = new TriVertex3[tri.VertexCount];
tri.GetVertices(vertices, vertices.Length);

var cells = new TriCell3[tri.TetrahedronCount];
tri.GetCells(faces, cells.Length);

var vertex = vertices[0];
Console.WriteLine("Vertex index = " + vertex.Index);
Console.WriteLine("Vertex point = " + vertex.Point);
Console.WriteLine("Vertex face index = " + vertex.FaceIndex);

var cell = cells[0];
Console.WriteLine("Cell index = " + cell.Index);
Console.WriteLine("Cells first vertex index = " + cell.GetVertexIndex(0));
Console.WriteLine("Cells second vertex index = " + cell.GetVertexIndex(1));
Console.WriteLine("Cells third vertex index =" + cell.GetVertexIndex(2));
Console.WriteLine("Cells fourth vertex index =" + cell.GetVertexIndex(3));

```

Individual elements can be found with their index as follows.

```

if(tri.GetVertex(index, out TriVertex3 vertex))
{
    //Vertex was found
}

```

The TriVertex3 and TriCell3 structs only refer to elements by their index in the triangulation. These indices can change if the triangulation changes. The data then becomes invalid and will need to be retrieved again. You can check if the triangulation has changed by the build stamp.

```

//Create the triangulation.
var tri = new Triangulation2<EIK>(points);

int buildStamp = tri.BuildStamp;

//Get the first vertex
TriVertex3 vertex;
tri.GetVertex(0, out vertex);

//Insert a new point.
tri.Insert(new Point2d(1,1));

if(buildStamp != tri.BuildStamp)
{
    //Triangulation has changed so vertex data maybe invalid. Will need to retrieve again.

    tri.GetVertex(0, out vertex);
    buildStamp = tri.BuildStamp;
}

```



