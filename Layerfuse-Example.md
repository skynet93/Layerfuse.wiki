# Test Case

Consider the case of the two GeoDataFrame A and B shown below. A has 5 polygons and B has 3.

![Image of GeoDataFrames A and B](https://raw.githubusercontent.com/skynet93/Layerfuse/main/Res/Polygons.png)

GeoDataFrame A has a size attribute _x_ and a density attribute _y_. These attributes have to be merged into the GeoDataFrame B. The areas of the polygons in A, areas of polygons in B and the area of overlap between polygons of A and polygons of B are known. The attribute values of the two GeoDataFrames A are given below.

| Polygon | Area | x  | y |
|---------|------|----|---|
| A1      | 14   | 70 | 5 |
| A2      | 20   | 80 | 4 |
| A3      | 15   | 30 | 2 |
| A4      | 25   | 75 | 3 |
| A5      | 10   | 60 | 6 |

The areas of the polygons in GeoDataFrame B and their areas of overlap with the polygons in GeoDataFrame A are given below. Note that the polygon B1 is not completely overlapped by the polygons in A.

| Polygon | Area | Overlap A1 | Overlap A2 | Overlap A3 | Overlap A4 | Overlap A5 |
|---------|------|------------|------------|------------|------------|------------|
| B1      | 20   | 5          | 9          | 6          | 0          | 0          |
| B2      | 15   | 0          | 6          | 4          | 4          | 1          |
| B3      | 25   | 0          | 0          | 0          | 16         | 4          |

The merged value of _x_ for polygon _B1_ will be <br></br> ![b1x]. <br></br>
The merged value of _y_ for polygon _B1_ will be <br></br> ![b1y]. <br></br>

[b1x]: https://render.githubusercontent.com/render/math?math=\frac{5}{14}\times{}70%2B\frac{9}{20}\times{}80%2B\frac{6}{15}\times{}30=73
[b1y]: https://render.githubusercontent.com/render/math?math=\frac{5}{20}\times{}5%2B\frac{9}{20}\times{}4%2B\frac{6}{20}\times{}2=3.65

Similarly, the merged value of _x_ and _y_ for polygon _B2_ will be 50 and 3.33 respectively.

The merged values of _x_ and _y_ for polygon _B3_ when computed in the same manner as above will be 72 and 2.88 respectively. However, these values may be underestimates because the contribution of a portion of the polygon _B3_ was not considered as there was no overlapping polygon in A. The values of 72 and 2.88 are computed for 20/25 (overlapped area/total area) of the polygon. An approximation of the attributes for the full area of the polygon may be obtained by dividing the attribute values with the share of the overlapped area. This approximation assumes that the features represented by the size and count variables in the unobserved portion of the polygon have the same average density as the features in the observed portion of the polygon. With this assumption, the adjusted values of _x_ and _y_ for polygon _B3_ will be 90 and 3.6 respectively.

# Test Code

The above test case can be demonstrated with the following code that uses the `layerfuse` function.

```
""" Testing the layerfuse function """

import geopandas as gpd
from shapely.geometry import Polygon

# Generating a GeoDataFrame A
polygonsA = list()
polygonsA.append(Polygon(zip([ 0,  2,  2,  0,  0],
                             [ 0,  0,  7,  7,  0])))
polygonsA.append(Polygon(zip([ 2,  7,  7,  2,  2],
                             [ 3,  3,  7,  7,  3])))
polygonsA.append(Polygon(zip([ 2,  7,  7,  2,  2],
                             [ 0,  0,  3,  3,  0])))
polygonsA.append(Polygon(zip([ 7, 12, 12,  7,  7],
                             [ 2,  2,  7,  7,  2])))
polygonsA.append(Polygon(zip([ 7, 12, 12,  7,  7],
                             [ 0,  0,  2,  2,  0])))

# Size Attributes
x_A = [ 70, 80, 30, 75, 60 ]
y_A = [  5,  4,  2,  3,  6 ]

geodatA = gpd.GeoDataFrame({"x":x_A, "y":y_A}, geometry=polygonsA)

# Generating a GeoDataFrame B
polygonsB = list()
polygonsB.append(Polygon(zip([ 1,  5,  5,  1,  1],
                             [ 1,  1,  6,  6,  1])))
polygonsB.append(Polygon(zip([ 5,  8,  8,  5,  5],
                             [ 1,  1,  6,  6,  1])))
polygonsB.append(Polygon(zip([ 8, 13, 13,  8,  8],
                             [ 1,  1,  6,  6,  1])))    

geodatB = gpd.GeoDataFrame(geometry=polygonsB)

# Plot
# ax = geodatA.plot(edgecolor="k")
# ax = geodatB.plot(ax = ax, facecolor="white", legend=True, edgecolor="k", alpha=.5)
# Note that third polygon in geodatB is not completely overlapped by geodatA.

fused_layer = layerfuse(geodatB, geodatA, size_cols=["x"], density_cols=["y"], show_overlap=True)
 
print("Before correction")
print(fused_layer)

# Correcting for partial overlap
fused_layer[["x","y"]] = fused_layer[["x","y"]].divide(fused_layer["_OVERLAP"], axis=0)

print("After correction")
print(fused_layer)
```

Produces the following outputs:
```
Before correction
                                            geometry     x         y  _OVERLAP
0  POLYGON ((1.00000 1.00000, 5.00000 1.00000, 5....  73.0  3.650000       1.0
1  POLYGON ((5.00000 1.00000, 8.00000 1.00000, 8....  50.0  3.333333       1.0
2  POLYGON ((8.00000 1.00000, 13.00000 1.00000, 1...  72.0  2.880000       0.8
After correction
                                            geometry     x         y  _OVERLAP
0  POLYGON ((1.00000 1.00000, 5.00000 1.00000, 5....  73.0  3.650000       1.0
1  POLYGON ((5.00000 1.00000, 8.00000 1.00000, 8....  50.0  3.333333       1.0
2  POLYGON ((8.00000 1.00000, 13.00000 1.00000, 1...  90.0  3.600000       0.8
```