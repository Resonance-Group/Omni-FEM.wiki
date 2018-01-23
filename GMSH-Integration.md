This wiki page will include information on how GMSH was integrated with the Omni-FEM. Since Omni-FEM uses GMSH version 3.0.4, this is the version that will be included. This page will be useful as there is no documentation provided with GMSH.

# Overview

GMSH is an open source mesh generator that is capable of generating 2-D and 3-D meshes. The version in Omni-FEM is exclusive to 2-D mesh generation. GMSH is capable of generating triangle and quadalateral meshes. Since DealII only uses quads as the mesh, Omni-FEM uses GMSH quad generator.

# Geometry Overview

For 2-D meshes, the structure of a model is as follows (in increasing dimension); vertex (0-D), lines/arcs (1-D), faces (2-D). Faces are composed of a set of lines and lines are composed of a set of vertexs. In GMSH, a face is represented by a "line loop". Lines are designated by their tag numbers which are assigned based on the order of creation, for the most part. A line loop is list of the tag numbers that form the face. Designating faces is required for 2-D meshes.

