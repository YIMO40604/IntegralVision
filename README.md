# IntegralVision

**Interactive 3D geometry and integral calculus** · 空间几何与积分可视化

IntegralVision grew out of a problem I encountered while preparing for the Mathematics I postgraduate entrance exam in China. I could follow the algebra of a surface integral, but I often struggled to picture the surface and decide where the integration limits came from.

The web app connects three views of the same problem: a moving point in space, the equation it satisfies, and the region of integration.

## Example · Rotating a line around a diagonal axis

Rotate the segment from $(0,0,0)$ to $(0,0,1)$ about the line $x=y=z$. What surface does it trace?

| Input | Value |
| --- | --- |
| Generating line | `x=0, y=0` |
| Rotation axis | `x=y=z` |
| Bounds | `0 <= x+y+z <= 1` |
| Angle | 360° |

Start with a point $P=(0,0,t)$ on the segment. As it rotates to $Q=(x,y,z)$, two quantities stay fixed for each choice of $t$.

- The projection onto the axis is unchanged, so $x+y+z=t$.
- The distance to the origin is unchanged, so $x^2+y^2+z^2=t^2$.

Eliminating $t$ gives the cone $xy+yz+zx=0$. Keeping the bounds $0 \le x+y+z \le 1$ selects the part swept out by the segment. The equation alone would include both infinite halves of the cone.

## Web prototype

- **Plot equations** and inspect surface intersections from three orthogonal views.
- **Animate rotations** around a straight axis and follow the derivation of the surface equation.
- **Explore integration bounds** in Cartesian, cylindrical and spherical coordinates for supported solids.
- **Study flux and circulation** for affine vector fields using the divergence theorem and Stokes’ theorem.

Built with JavaScript, Three.js and WebGL. The standalone build is called `IntegralVision.html` and runs locally in a WebGL-enabled browser.

## Scope

The plots use numerical sampling. Fine features and intersections near discontinuities may be missed. The derivations cover supported geometric models and vector fields, so check the assumptions before applying them to a new problem.
