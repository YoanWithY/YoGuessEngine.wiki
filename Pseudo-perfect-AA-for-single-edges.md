# The Principle
For perfect AA one must calculate the shape's coverage of the pixel. To keep things simple we assume that we deal with straight lines that indicate the edge of a shape. Let us also assume that we can efficiently calculate the distance of the pixel center to the edge. Assuming the coverage to be proportional to 1 - the distance inset by half a pixel is a common approximation, which in fact produces the correct result if the edge ist axis aligned, but fails detecting coverage if the edge intersects the pixel at an angle. I here try to work out a way to (more) accurately calculate the coverage by introducing a second geometrical property. I chose to use the angle of the edge to the x-axis. Other configurations are possible as well, the only requirement is that the property should be a constant on the edge to all pixel, or at least be directly interpolateable by the vertex processing pipeline. Using the angle to the x-axis leads to the following geometrical representations:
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
| $\displaystyle X(x) = E(t) \Rightarrow$ | finding $x_1$ |
| $\displaystyle x_1 = S_x + \frac{\overrightarrow{d}_yS_y}{\overrightarrow{d}_x} $ | the x intersection with the lower pixel boundary |
| $\displaystyle w = 1-x_1$ | the width of the triangle intersection |
| $\displaystyle h = \tan(\alpha) \cdot w$ | the height of the triangle intersection |
| $\displaystyle A = \frac{1}{2}wh $ | the area of the coverage |

Alternatively the area can also be calculated by integrating the linear function of the edge:
| Example 1 | Example 2 |
| --- | --- |
| ![image2](https://user-images.githubusercontent.com/114243111/209447943-a4b8d831-6f06-4795-a9c5-82339882b90c.svg) | ![image3](https://user-images.githubusercontent.com/114243111/209447948-425f388c-f4a7-479e-ad26-4b98f316197d.svg) |

The math being:
| symbol | explanation |
| --- | --- |
| $\displaystyle e(x) = mx+n $ | the linear function of the edge with |
| $\displaystyle m = \frac{-\overrightarrow{d}_x}{\overrightarrow{d}_y}$ | the slope of the edge |
| $\displaystyle n = S_y - m \cdot S_x$ | the elevation of the edge |
| $\displaystyle E(x) = \frac{1}{2} m x^2 + n x + C$ | the antiderivative of the edge |
| $\displaystyle A(a,b) = E(b) - E(a)$ | the area under the edge between $a$ and $b$ |
| $\displaystyle = \frac{m}{2} (b^2 - a^2) + n(b-a)$ | the outwritten form of $A$ |

By doing some thinking one finds that it is sufficient to evaluate the area for distances $d \in [0, \sqrt{2} / 2]$ and angles $\alpha \in [0°, 45°]$ as the other values are symmetrical cases or require an addition of $1/2$ (if $d$ is negative). In the case of the quadratic pixel this means that $a = \mathrm{clamp}(x_1, 0 ,1)$ and $b = 1$. The plot of $A$ for $d$ and $\alpha$ in the specified range can be stored in a 2D LUT and accessed as a texture during fragment processing.

| 2D LUT | 3D Plot |
| --- | --- |
| ![out](https://user-images.githubusercontent.com/114243111/209452099-327d584a-87d9-4a9e-b137-0dbc5e26fe6c.png) | <img src="https://user-images.githubusercontent.com/114243111/209452647-96bdbca0-797b-4f0e-a215-4bec8a3bb7c1.png" width="256"> |

Here $x \rightarrow d \in [0, \sqrt2 /2]$ and $y \rightarrow\alpha \in [0, \pi/4]$, where $+x$ is right and $+y$ is up. The complete formalization of the coverage function is:

$$c : [0, \sqrt{2} / 2] \times [0, \pi /4] \rightarrow [0,1/2], (d,\alpha) \mapsto A(\mathrm{clamp}(x_1(d,\alpha), 0,1), 1)$$

# Resolution
As we are now working with a value discrete LUT we must consider the target resolution in order to build the LUT appropriately. Assuming SDR display panels we will most likely work with 8 bpc. As we currently approximate a pixel to be a single homogenous quad the coverage factor only needs to influece the alpha as it influences all other color components equally. Accordingly 8 bit resolution for the LUT data is sufficient for accurate results in this manner. The second consideration is the resolution of the arguments. There should be enough resolution so that any 8 bit value is addressed accordingly. For $\alpha = 0$ the covarage function $c$ simplifies to $\max(1/2 - d, 0)$. As $d \in [0,\sqrt 2 / 2]$ the we want to map the width $w$ in such a way that $[0,1/2] \mapsto [0, 255]$ which yields;
$$\frac{1/2}{2\sqrt 2} = \frac{255}{w} \rightarrow w = 255 \sqrt 2 = 362$$
As the angle is a continues in a way that its influence is not easily predictable I chose 128 as sufficient for the height, as it adds up to 256 when the symmetric cases are counted.
| 2D LUT | 3D Plot | 3D Plot 16 Bit |
| --- | --- | --- |
| ![out](https://user-images.githubusercontent.com/114243111/209466735-fddcf577-3800-4f09-9576-44b5d65be9cd.png) | <img src="https://user-images.githubusercontent.com/114243111/209466921-c1f5350e-b005-4167-a618-5b274b960b8a.png" width="362"> | <img src="https://user-images.githubusercontent.com/114243111/209543269-79129406-a160-428d-88b3-5f9bfc9b317e.png" width="362"> |

# Implementation
Till now we assumed to be able to have accurate access to the $\mathrm{SDF}$ and angle of the edge to the x-axis. Now I want to show how this can effectively and efficiently be realized using the the OpenGL rendering pipeline and mechanics.

## The LUT
This is probably the simplest part to implement as it only involves translating the mathematical function to code of some type.

<details><summary>Example implementation in C</summary>
<p>

```c
static GLuint genAALUT()
{
    GLuint texture;
    glGenTextures(1, &texture);
    glBindTexture(GL_TEXTURE_2D, texture);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_R, GL_MIRRORED_REPEAT);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_EDGE);

    unsigned int width = 362, height = 128;
    double d = 0, m = 0, n = 0, sina, cosa;
    double a = 0, a1, A;
    double dx = 0, x1;
    double dy = 0;
    double Sx = 0;
    double Sy = 0;
    unsigned char data[128][362];

    for (int y = 0; y < height; y++)
    {
        for (int x = 0; x < width; x++)
        {
            d = x / (double)(width - 1) * sqrt(2.0) / 2.0;
            a = y / (double)(height - 1) * PI / 4.0;

            if (d > 0)
            {
                if (a > 0)
                {
                    sina = sin(a);
                    cosa = cos(a);
                    dx = d * sina;
                    dy = -d * cosa;
                    Sx = 0.5 + dx;
                    Sy = 0.5 + dy;
                    m = sina / cosa;
                    n = Sy - m * Sx;

                    x1 = Sx + dy * Sy / dx;

                    a1 = max(min(x1, 1), 0);
                    A = m / 2 * (1 - a1 * a1) + n * (1 - a1);
                }
                else
                {
                    A = max(-d + 0.5, 0);
                }
            }
            else
            {
                A = 0.5;
            }
            double As = min(A, 0.5) * 2;
            data[y][x] = (unsigned char)(As * 255);
        }
    }
    glPixelStorei(GL_UNPACK_ALIGNMENT, 1);
    glTexImage2D(GL_TEXTURE_2D, 0, GL_R8, width, height, 0, GL_RED, GL_UNSIGNED_BYTE, data);
    return texture;
}
```

</p>
</details>

Note that you will most likely want to use the full range of the 8 bpp which means you will get normalized results $\in [0, 1]$ in GLSL. Also the detection of the symmetric cases must be delt with in some way.

<details><summary>Example GLSL fragment shader implementation</summary>

```GLSL
in float distance;
in float angle;

layout(binding = 0) uniform sampler2D LUT;

float coverage(){
	if(distance >= 0){
		return clamp(texture(LUT, vec2(distance, angle)).x / 2, 0, 1);
	}

	return clamp(1 - texture(LUT, vec2(-distance, angle)).x / 2, 0, 1);
	
}
```
Note that the return of the texture value is divides by 2 and also that `angle` and `distance` here are already normalized (remapped to [0, 1]).
</details>

## The Edge SDF
### The standard way
Consider a straight line going through the not equal points $A$ and $B$ with unit normal $\hat{n}$. The distance to a pixel center (point) $P$ in 2D space can be calculated by:
```math
\mathrm{SDF}(P) = \overrightarrow{AP} \cdot \hat{n}$$
```
were
```math
\hat{n} = \mathrm{normalize} \left ( \begin{pmatrix} A_x - B_x \\ B_y - A_y \end{pmatrix} \right )
```
which is indeed not very computationally intensive as $\hat{n}$ is constant for an edge and thus can theoretically be calculated once and kept as a constant vertex attribute. The problem with this is that once the shape is rotated the normal is not current anymore and must be updated every time a rotation accrues. That is why we will use a different method instead. We will calculate the distance by using interpolation.

### The interpolation way
Consider the line through $A$ and $B$ again. If we want to build a $SDF$ for a certain limited range, we can draw a rectangle representing the stroke of the line there the two point on the positiv distance side hold a vertex attribute with their (positive) distance to the edge and the other both holding the negativ distance. This yields a linear gradient describing the Euclidian distance to the edge. This can than be rendered using 2 triangles.

This method has the advantage that it is independent of the normal of the edge which means that this construction can be translated and rotated without any further adjustments. When it comes to scaling the stored distance must be multiplied with the scaling factor which leads to an expansion or reduction of the original range which may lead to problems. If the scaling factor is grater than 1 it leads to larger triangles than necessary which leads to unnecessary fragment processing. If the scaling factor is smaller than 1 the range might shrink below the required range making it not possible to fulfil the mathematical model. To address this, one can either accept potentially wasted fill rate and allow upscaling while having a construction which is larger than the minimum requirements to also allow downscaling or catch scaling and rebuild the VAO. Which method is preferable depends on the size of the VAO, the probability for scaling events and the requirement for maximum performance optimization.

# Advantages and Limitations
There are some hard limitations with this method. First of all, the precision of the method is dependent to the precision of the the LUT. This is rather obvious but something to keep in mind.