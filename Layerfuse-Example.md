# Example Case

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

The merged value of _x_ for polygon _B1_ will be </br></br>  
![b1x].

[b1x]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{5}{14}\times{}70+\frac{9}{20}\times{}80+\frac{6}{15}\times{}30=73

