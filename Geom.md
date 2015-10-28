## Computational Geometry

- [The Algorithmist](http://www.algorithmist.com/index.php/Category:Computational_Geometry)


### Basics
#### Lines

- `y = mx + b`
- `ax + by + c = 0`


#### Circles

- `(x-a)**2 + (y-b)**2 = r**2 ((a, b) is center)`
- Circumference: `C = 2 * pi * r`
- Arc length: `s = (theta / 360) * C`
- `pi radians = 180 degrees` (look for degree-to-radian conversion functions in the stdlib)
- Length of chord: `l = 2 * r**2 * (1 - cos(theta))`
- Area: `A = pi * r**2`
- Area of sector: `a = theta / 360 * A`
- The area of a Segment of a circle can be found by subtracting the area of the
  corresponding Sector with the area of an Isosceles Triangle with sides:
  r, r, and Chord-length


#### Triangles

- Area: `1/2 * b * h`
- Perimeter `p` is the sum of the sides
- Semiperimeter `s` is `1/2 * p`
- Heron's Formula: `A = sqrt( s × (s − a) × (s − b) × (s − c) )`
- Radius of inscribed circle: `r = A / s`
- Radius of outscribed circle: `R = (a × b × c) / (4 × A)`
- Law of Cosines: `c**2 = a**2 + b**2 − 2 × a × b × cos(γ)`
- Law of Sines: `(a / sin(α)) = (b / sin(β)) = (c / sin(γ))`


#### Rectangles

- Trapezoid Area: `A = 0.5 × ( w1 + w2 ) × h`

#### Great-Circle Distance

The distance between two points on the surface of a sphere.
The points are specified by their Latitude and Longitude.
Latitude and Longitude are given by `(φ, λ)`.
*In most programming languages, trig functions take radians.*

- `d = r * Δσ`
- `Δσ = arccos( sin(φ_1) * sin(φ_2) + cos(φ_1) * cos(φ_2) * cos(Δλ) )`
- `Δλ = λ_2 - λ_1`


#### [Polygons](https://en.wikipedia.org/wiki/Polygon)
#### Other
### Graham Scan (Convex Hull)

- [Convex hull](https://en.wikipedia.org/wiki/Convex_hull)
- [Convex hull algorithms](https://en.wikipedia.org/wiki/Convex_hull_algorithms)
- [Graham scan](https://en.wikipedia.org/wiki/Graham_scan)


### Intersections
#### Segment Intersection
#### Objects
### Divide And Conquer

