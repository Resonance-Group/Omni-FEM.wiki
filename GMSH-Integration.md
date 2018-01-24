This wiki page will include information on how GMSH was integrated with the Omni-FEM. Since Omni-FEM uses GMSH version 3.0.4, this is the version that will be included. This page will be useful as there is no documentation provided with GMSH.

# Overview

GMSH is an open source mesh generator that is capable of generating 2-D and 3-D meshes. The version in Omni-FEM is exclusive to 2-D mesh generation. GMSH is capable of generating triangle and quadrilateral meshes. Since DealII only uses quads as the mesh, Omni-FEM uses GMSH quad generator.

# Geometry Overview

For 2-D meshes, the structure of a model is as follows (in increasing dimension); vertex (0-D, GVertex), lines/arcs (1-D, GEdge), faces (2-D, GFace). Faces are composed of a set of lines and lines are composed of a set of vertexes. In GMSH, a face is represented by a "line loop". Lines are designated by their tag numbers which are assigned based on the order of creation, for the most part. A line loop is list of the tag numbers that form the face. Designating faces is required for 2-D meshes. When adding geometries to GMSH, the API will return pointers of the recently added geometry entity.

All geometry pieces within GMSH contain their own tag number which can be accessed from the GMSH API. Each category of geometry (vertex, line, face) contain their own set of tags.

A face is also comprised of a holes which are also designated by a line loop. A hole would is basically a face within a face. For holes, two faces cannot share a GEdge. If they do, then GMSH sends an error stating that a matrix has reach singularity and will then go into an infinite loop. Setting the mesh size for a particular face does not occur within the mesh attributes data structure of the face but rather is set to the GVertexs or GEdges. This depends on a particular bit setting for the program. This setting is found in the CTX data structure.

# Algorithm Overview

Any algorithm that is used to convert user geometry into GMSH geometry for 2-D would need to do the following:

1) Convert all vertices into GVertex. Also set the mesh size of the vertex and the mesh method that will be used. Again, this depends on the setting in CTX. It would be wise to store the generated tag number some where in the program for quick reference for the next step. Or, you may store the pointer of the vertex.

2) Convert all lines into GEdges. The program will need a pointer to the "first" GVertex and a pointer to the "second" GVertex in order to create the GEdge. Once added, the next part would be to set the mesh settings of the line depending on the setting found in CTX. In the 3.0.4 release, there is no clear cut path for adding in arcs. There exists a function that will add an arc based on the first, second, and center GVertex. However, calling this function will result in an error message because this part was not coded by the developers at that time. However, in the pre-release 3.0.7, there exists a beta API header file which allows the user to add in an arc to GMSH model. Upon further research, the series of function calls that the beta header file performs in order to add the arc to the model also exists within the 3.0.4 release. A simple editing of the source code allowed Omni-FEM to add in arcs utilizing the location of the GMSH function for adding in arcs based on the first, second, and center GVertex. 

3) The next step in the process would then be to add in all of the faces into the GMSH model. What Omni-FEM does is to create a list of all of the "closed paths" that the user has defined. It would be better to create this data structure as the user is creating their geometry model; however, this feature was not added at this time and remains as a future improvement to the algorithm. Currently, when the user clicks on the mesh icon in the toolbar, Omni-FEM will begin to find all of the closed paths within the geometry. A closed path is a series of edges starting from edge x and ending at edge x which forms a polygon. The algorithm starts at a random edge and then finds the shortest path to loop back upon itself. Once a closed path is found, the program will mark all of the edges as visited and repeats itself until all edges are visited. The series of paths (or closed paths) are stored in a vector list. A closed path data structure contains the data for the bounding box, the center of the polygon, a list of all of the holes within the closed path and a list of all of the block labels within the closed path. Once Omni-FEM finds all of the closed paths, the program will then scan the entire vector to find which closed paths are within the other closed paths based on the bounding box location. The program will also scan through all of the block labels and any block label found to be within the bounding box of the closed path, is stored for later analysis.

The program will run a detect hole algorithm in order to locate all of the top level holes for a particular closed path. THe program will run another algorithm that will detect which block label belongs to the closed path (as there can be many block labels contained in one closed path). These algorithms are detailed in another section. 

Typically speaking, steps 2 and 3 can be performed at the same time. In Omni-FEM, this is the case, when the faces are being created, the program is adding the edges to the GMSH model and storing the edges in their appropriate vectors. For adding faces to the GMSH model, the vector is a vector of a vectors and is structured as such: the first vector is a vector of GEdges that makes up the actual closed path. Aftwards, the vectors are a vector of GEdges denoting the holes of the face. Remember that only the top level hole needs to be added and two holes are not allowed to share common edges. 

# Geometry Algorithms Overview

This section provides an overview of the geometry algorithms that Omni-FEM used in order to construct the GMSH geometry.

## Hole Detection Algorithm

Hole Detection

## Block Label Detection Algorithm

Block Labels

## Winding Number Algorithm

Winding Number

## Closed Path Detection Algorithm

Closed Path detection

## Forgotten Label Algorithm

Forgotten label

# Setting GMSH Settings

Settings
