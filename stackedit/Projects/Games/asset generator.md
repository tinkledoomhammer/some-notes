Types
Construct
* has parameters
* a dict or something
* method; render
* output format

Render targets / output formats
* points 2d/3d
* path 3d/3d
* surface 2d/3d
* mesh

Fixed vs parameter values
need to encode formulas

Parameter formats
* angle
* scalar
* transformation (?)
* 

Partial constructs: precalc what can be precalculated, track the effect of changes to unbound parameters?

To research: animation of godot's ArrayMesh class
`

## Hierarchical csg
* use anchors and parameters
* compute transforms based on anchors
* Perhaps they are treated like parameters
* i.e. 
	* baseEdge(lod, base, tip) -> path
		* interpolates between base and tip with a # of steps depending on lod
	* edges(lod, base, tip) -> surface
		* creates a surface that 
			* generates a baseEdge with lod, and an offset base and tip
			* generates an number of other paths based on lod by duplicating and rotating the base edge
			* joins the edges into a mesh
	* 
** how do skeletons work? **

an example:
design area = Vec3(1,1,2)
c1 = circle( center = .5, .5, 0,  axis = +0,0,1, radius = 0.5, 0, 0 )
 center specified in design area, axis is the center of rotation (normal from center), radius is the point on the circle where drawing starts
 

circle has point_at_theta, maybe point at time
all paths have point at (time, length)

p1 = path_from_segments(smoothness = 0.5, points = [.....]

hard points
point generators
line generators
surfaces
each stage has 2 things going on
* parameterization/hardness
* normals. can points have normals? probably for circles

normals
* circle has a center, axis, radius
* the axis is a normal
* to generate lines (i.e. from one circle to another) a normal should be used
* to generate surfaces between the lines, they have normals
* at each stage, smoothness is a thing
	* circles -> paths smooth means that all points are on the circle and normals are radial (not sure what non-radial normals would mean)
	* paths carry over the normal they got from the circle's radius, perhaps with modification
	* when the paths are used to generate surfaces, smoothness means that surface normals are interpolated beteen vertexes to generate fragment normals, where flatness means that the entire surfade gets the same (presumably averaged) normal

parameterization
* each object can have an arbitrary number of params


## new approach : type out a simple example
* make sure that I can read it and then work on the interface

### a finger
```coord system
x: right
y: up
z: toward camera

finger: seg1 -> seg2 -> seg3
joint seg1-> seg2 hinge
	axis z
	handle unit_x
	zero: unit_x
	max : - unit_y
joint segment 2->3 hinge
	same as the first joint

seg1 box coords local
	start [ 0, 0, 0 ]
	size [ 1, 0.4, 0.4 ]
	seg1->segs2
		location [ 1, 0.2, 0.2 ]
		bond circle
			center [ 1, 0.2, 0.2 ]
			axis [ 1, 0 , 0]
seg2 box coords parent
	start [ 1, 0, 0 ]
	size [ 0.8, 0.35, 0.35 ]
	seg2->seg3
		location [ 1.8, 0.2+(0.5)0.35, 0.2+0.35/2 ]
	seg1->2
		location [ 1, 0.4/2, 0.4/2 ]
seg3 box coords parent
	start [1.8, 0, 0]
	size [0.5, 0.3, 0.3] 
	seg2->3
		//same as seg2.box


center-aligned, relative
seg1
	start [ 0, 0, 0]
	bounds [0, -.5, -.5] to [1, .5, .5]
	joint(child1)
		center "local" [1, 0, 0] or ("end, center, center")
		type hinge relative
		axis [0, 0 ,1]
		handle [1, 0, 0]
		minimum [1, 0, 0] // could this just be the same as handle
		maximum [0, -1, 0]
		edge circle
			center hinge.center
			axis hinge.handle
			radius unit_y
		bounds(local) // the box of the child
			minimum [0, -.3, -.3] 
			maximum [	0.7, .3, .3 ]
	joint(parent)
		edge circle
			center [ 0, 0, 0]
			axis unit_x
			radius unit_y
		contents 
			... arcs connecting the parent edge to the child
	contents
		child (seg2)
		surface parent-edge -> child-edge

seg2 // or perhaps a way to duplicate + modify another object
	start [0,0,0]
	design_bounds_min [0, -.5, -.5]	
	design_bounds_max [1, .5, .5 ]
	joint(parent)
		edge circle
			center [ 0, 0, 0 ]
			axis unit_x
			radius unit_y
		contents
			... arcs connecting to the parent
	joint (child1)
		center "local" [1, 0, 0] or ("end, center, center")
		type hinge relative
		axis [0, 0 ,1]
		handle [1, 0, 0]
		minimum [1, 0, 0] // could this just be the same as handle
		maximum [0, -1, 0]
		edge circle
			center hinge.center
			axis hinge.handle
			radius unit_y
		bounds(local) // the box of the child
			minimum [0, -.3, -.3] 
			maximum [	0.6, .3, .3 ]
	contents
		child1
		surface straight join
			self.joint(parent).edge
			self.joint(child1).edgesta
```






.


> Written with [StackEdit](https://stackedit.io/).
<!--stackedit_data:
eyJoaXN0b3J5IjpbLTE3NDY3ODIwNywtMTEzMDk3NzkzLDU1OD
U1NzQ5MCwxOTM3MTUzMDc1LC0xNjcwNDk4NTM0LC0yMDc2MzI5
NTUzLDI4NDUyMTgzNCwtNjE5NzU2NiwtMjA1MTA0NTI4MiwtMz
U4ODE5NzQyLC0xMDEwMzg3MTE3LDUxNzA4Nzk0NCwxNzg0MDEw
OTg5LC03MTA0Nzc3MDldfQ==
-->