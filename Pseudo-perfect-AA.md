# The Principle
For perfect AA one must calculate the shape's coverage of the pixel. To keep things simple we assume that we deal with straight lines that indicate the edge of a shape. Let us also assume that we can efficiently calculate the distance of the pixel center to the edge. Assuming the coverage to be proportional to the distance is a common approximation, which in fact produces the correct result if the edge ist axis aligned, but fails detecting coverage if the edge intersects the pixel at an angle. I here try to work out a way to (more) accurately calculate the coverage by introducing a second geometrical property. I chose to use the angle of the edge to the x-axis. Other configurations are possible as well, the only requirement is that the property should be a constant on the edge to all pixel, or at least be directly interpolateable by the vertex processing pipeline. Using the angle to the x-axis leads to the following geometrical representations:
| Basic | Extended |
| --- | --- |
| ![image0](https://user-images.githubusercontent.com/114243111/209438152-cf80eb09-d720-4e9c-91d4-3ee8b72cc92d.svg) | ![image1](https://user-images.githubusercontent.com/114243111/209438161-49e29548-8798-4b25-ac58-ae01d4e31d67.svg) |

The Extend version is constructed by using the following properties:
| symbol | explanation |
| --- | --- |
| $\displaystyle P = (0.5, 0.5)$ | the pixel center |
| $\displaystyle d = \mathrm{SDF}(P)$ | the signed distance to the edge |
| $\displaystyle \alpha \in [0°, 90°]$ | the angle of the edge to to x-axis in CCW |
| $\displaystyle \alpha' = \alpha$ | helps the construction of $\overrightarrow{d}$ |
| $\displaystyle \overrightarrow{d} = (d \cdot \sin(\alpha), -d \cdot \cos(\alpha))$ | the vector pointing from $P$ to the edge |
| $\displaystyle S = P + \overrightarrow{d}$ | a (actually the closest) point on the edge |
| $\displaystyle \overrightarrow{u} = (-\overrightarrow{d}_y, \overrightarrow{d}_x)$ | the directional part of the edge|
| $\displaystyle X(x) = x \cdot (1, 0)$ | the x-axis |
| $\displaystyle E(t) = S + t \cdot \overrightarrow{u}$ | the edge |
| $\displaystyle X(x) = E(t) \Rightarrow$ | finding $x$ |
| $\displaystyle x = S_x + \frac{\overrightarrow{d}_yS_y}{\overrightarrow{d}_x} $ | the x intersection with the lower pixel boundary |
| $\displaystyle w = 1-x$ | the width of the triangle intersection |
| $\displaystyle h = \tan(\alpha) \cdot w$ | the height of the triangle intersection |
| $\displaystyle A = \frac{1}{2}wh $ | the area of the coverage |
