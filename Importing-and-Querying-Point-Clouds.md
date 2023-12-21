# Point Clouds

Point clouds can be loaded like this:
```csharp
var a = PointCloud.Import("scan.pts"); // in-memory, limited size
WriteLine(a.PointCount);
WriteLine(a.Bounds);
```

By specifying an additional location for out-of-core data, all size limits will be removed.
```csharp
var a = PointCloud.Import("scan.pts", @"C:\Data\mystore"); // out-of-core, unlimited size
var key = a.Id;
```

When using a store, the imported dataset will also be stored permanently and can be loaded again directly from the store, which is very fast:
```csharp
var a = PointCloud.Load(key, @"C:\Data\mystore");
```

## Operations
Point clouds can be merged into larger ones.
```csharp
var a = PointCloud.Import("scan1.pts");
var b = PointCloud.Import("scan2.pts");
var m = a.Merge(b);
```
By the way, *a* and *b* are not touched by the merge operation and are still valid.
Internally, *m* will of course efficiently reuse the data already stored for *a* and *b*.

## Queries

### Planes
```csharp
// All points within maxDistance of given plane.
QueryPointsNearPlane(Plane3d plane, double maxDistance)

// All points within maxDistance of ANY of the given planes.
QueryPointsNearPlanes(Plane3d[] planes, double maxDistance)

// All points NOT within maxDistance of given plane.
QueryPointsNotNearPlane(Plane3d plane, double maxDistance)

// All points NOT within maxDistance of ALL the given planes.
QueryPointsNotNearPlanes(Plane3d[] planes, double maxDistance)
```

### Polygons
```csharp
// All points within maxDistance of given polygon.
QueryPointsNearPolygon(Polygon3d plane, double maxDistance)

// All points within maxDistance of ANY of the given polygons.
QueryPointsNearPolygons(Polygon3d[] planes, double maxDistance)

// All points NOT within maxDistance of given polygon.
QueryPointsNotNearPolygon(Polygon3d plane, double maxDistance)

// All points NOT within maxDistance of ALL the given polygons.
QueryPointsNotNearPolygons(Polygon3d[] planes, double maxDistance)
```

### Box
```csharp
// All points inside axis-aligned box (including boundary).
QueryPointsInsideBox(Box3d box)

// All points outside axis-aligned box (excluding boundary).
QueryPointsOutsideBox(Box3d box)
```

### Convex Hull
```csharp
// All points inside convex hull (including boundary).
QueryPointsInsideConvexHull(Hull3d convexHull)

// All points outside convex hull (excluding boundary).
QueryPointsOutsideConvexHull(Hull3d convexHull)
```

### Enumerate Cells

```csharp
// Enumerates (out-of-core) all points in a point cloud in chunks.
// A chunk corresponds to an octree cell of size given by by cellExponent.
// Cell size is 2^cellExponent, e.g. -2 gives 0.25, -1 gives 0.50, 0 gives 1.00, 1 gives 2.00, and so on.
EnumerateCells(int cellExponent)
```

#### Filtering
The `EnumerateCells` function returns a sequence of `CellQueryResult` objects (one per cell).
A `CellQueryResult` does not contain actual point data, so it is very cheap and fast to generate, and the sequence can be used for filtering out relevant cells (e.g. cells in a certain region).

```csharp
// get all cells of size 1 (=2^0) with a Z location between -1 and +1
var xs = pointcloud
           .EnumerateCells(0)
           .Where(x => x.Cell.Z >= -1 && x.Cell.Z <= +1)
           ;
```


#### Extracting point data

Use `GetPoints` on a `CellQueryResult` to extract points located within the cell,
where the `fromRelativeDepth` parameter controls the density of the extracted points.
You can use a large value (e.g. int.MaxValue) to extract the most detailed LoD.

```csharp
// Returns points inside cell from LoD at given relative depth,
// where 0 means points in cell itself, 1 means points from subcells, aso.
Chunk GetPoints(int fromRelativeDepth)
````

You can also include points from neighboring cells by specifying an additional `kernel` size,

```csharp
Chunk GetPoints(int fromRelativeDepth, Box3i kernel)
```
where `Box3i(V3i(-1,-1,-1), V3i(+1,+1,+1))` will include all direct neighbours, i.e. a total of `3 x 3 x 3 = 27` cells.

The kernel size does not need to be the same in all directions.
For example, if you want to include an additional ring of 2 cells in X- and Y-direction, but none in Z-direction, you would use `Box3i(V3i(-2,-2,-0), V3i(+2,+2,0))`. This would include a total of `5 x 5 x 1 = 25` cells.