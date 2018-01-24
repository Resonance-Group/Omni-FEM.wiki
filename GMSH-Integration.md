This wiki page will include information on how GMSH was integrated with the Omni-FEM. Since Omni-FEM uses GMSH version 3.0.4, this is the version that will be included. This page will be useful as there is no documentation provided with GMSH.

# Overview

GMSH is an open source mesh generator that is capable of generating 2-D and 3-D meshes. The version in Omni-FEM is exclusive to 2-D mesh generation. GMSH is capable of generating triangle and quadalateral meshes. Since DealII only uses quads as the mesh, Omni-FEM uses GMSH quad generator.

# Geometry Overview

For 2-D meshes, the structure of a model is as follows (in increasing dimension); vertex (0-D, GVertex), lines/arcs (1-D, GEdge), faces (2-D, GFace). Faces are composed of a set of lines and lines are composed of a set of vertexs. In GMSH, a face is represented by a "line loop". Lines are designated by their tag numbers which are assigned based on the order of creation, for the most part. A line loop is list of the tag numbers that form the face. Designating faces is required for 2-D meshes. 

All geometry pieces within GMSH contain their own tag number which can be accessed from the GMSH API. Each category of geometry (vertex, line, face) contain their own set of tags.

A face is also comprised of a holes which are also designated by a line loop. A hole would is basically a face within a face. For holes, two faces cannot share a GEdge. If they do, then GMSH sends an error stating that a matrix has reach singularity and will then go into an infinite loop. Setting the mesh size for a particular face does not occur within the mesh attributes data structure of the face but rather is set to the GVertexs or GEdges. This depends on a particular bit setting for the program.

# Algorithm Overview

Any algorithm that is used to convert user geometry into GMSH geometry for 2-D would need to do the following:
1) Convert all vertices

