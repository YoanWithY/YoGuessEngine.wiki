# The Principle
For perfect AA one must calculate the shape's coverage of the pixel. To keep things simple we assume that we deal with straight lines that indicate the edge of a shape. Let us also assume that we can efficiently calculate the distance of the pixel center to the edge. Assuming the coverage to be proportional to the distance is a common approximation, which in fact produces the correct result if the edge ist axis aligned, but fails detecting coverage if the edge intersects the pixel at an angle. I here try to work out a way to accurately calculate the coverage by introducing a second geometrical property. I chose to use the angle of the edge to the x-axis but other configurations are possible as well. This leads to the following geometrical representations:
| Basic | Extended |
| --- | --- |
| ![image0](https://user-images.githubusercontent.com/114243111/209438152-cf80eb09-d720-4e9c-91d4-3ee8b72cc92d.svg) | ![image1](https://user-images.githubusercontent.com/114243111/209438161-49e29548-8798-4b25-ac58-ae01d4e31d67.svg) |
The Extend version is constructed by using the following properties:
> $P = (0.5, 0.5)$ the pixel center