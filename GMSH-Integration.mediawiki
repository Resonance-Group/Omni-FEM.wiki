This wiki page will include information on how GMSH was integrated with the Omni-FEM. Since Omni-FEM uses GMSH version 3.0.4, this is the version that will be included. This page will be useful as there is no documentation provided with GMSH.

# Overview

GMSH is an open source mesh generator that is capable of generating 2-D and 3-D meshes. The version in Omni-FEM is exclusive to 2-D mesh generation. GMSH is capable of generating triangle and quadrilateral meshes. Since DealII only uses quads as the mesh, Omni-FEM uses GMSH quad generator.

# Geometry Overview

For 2-D meshes, the structure of a model is as follows (in increasing dimension); vertex (0-D, GVertex), lines/arcs (1-D, GEdge), faces (2-D, GFace). Faces are composed of a set of lines and lines are composed of a set of vertexes. In GMSH, a face is represented by a "line loop". Lines are designated by their tag numbers which are assigned based on the order of creation, for the most part. A line loop is list of the tag numbers that form the face. Designating faces is required for 2-D meshes. When adding geometries to GMSH, the API will return pointers of the recently added geometry entity.

All geometry pieces within GMSH contain their own tag number which can be accessed from the GMSH API. Each category of geometry (vertex, line, face) contain their own set of tags.

A face is also comprised of a holes which are also designated by a line loop. A hole would is basically a face within a face. For holes, two faces cannot share a GEdge. If they do, then GMSH sends an error stating that a matrix has reach singularity and will then go into an infinite loop. Setting the mesh size for a particular face does not occur within the mesh attributes data structure of the face but rather is set to the GVertexs or GEdges. This depends on a particular bit setting for the program. This setting is found in the CTX data structure.

# Algorithm Overview

Any algorithm that is used to convert user geometry into GMSH geometry for 2-D would need to do the following:

1) Convert all vertices into GVertex. Also set the mesh size of the vertex and the mesh method that will be used. Again, this depends on the setting in CTX. It would be wise to store the generated tag number some where in the program for quick reference for the next step. Or, you may store the pointer of the vertex. Omni-FEM stores the tag number of the GVertex in the node data structure.

2) Convert all lines into GEdges. The program will need a pointer to the "first" GVertex and a pointer to the "second" GVertex in order to create the GEdge. Once added, the next part would be to set the mesh settings of the line depending on the setting found in CTX. In the 3.0.4 release, there is no clear cut path for adding in arcs. There exists a function that will add an arc based on the first, second, and center GVertex. However, calling this function will result in an error message because this part was not coded by the developers at that time. However, in the pre-release 3.0.7, there exists a beta API header file which allows the user to add in an arc to GMSH model. Upon further research, the series of function calls that the beta header file performs in order to add the arc to the model also exists within the 3.0.4 release. A simple editing of the source code allowed Omni-FEM to add in arcs utilizing the location of the GMSH function for adding in arcs based on the first, second, and center GVertex. 

3) The next step in the process would then be to add in all of the faces into the GMSH model. What Omni-FEM does is to create a list of all of the "closed paths" that the user has defined. It would be better to create this data structure as the user is creating their geometry model; however, this feature was not added at this time and remains as a future improvement to the algorithm. Currently, when the user clicks on the mesh icon in the toolbar, Omni-FEM will begin to find all of the closed paths within the geometry. A closed path is a series of edges starting from edge x and ending at edge x which forms a polygon. The algorithm starts at a random edge and then finds the shortest path to loop back upon itself. Once a closed path is found, the program will mark all of the edges as visited and repeats itself until all edges are visited. The series of paths (or closed paths) are stored in a vector list. A closed path data structure contains the data for the bounding box, the center of the polygon, a list of all of the holes within the closed path and a list of all of the block labels within the closed path. Once Omni-FEM finds all of the closed paths, the program will then scan the entire vector to find which closed paths are within the other closed paths based on the bounding box location. The program will also scan through all of the block labels and any block label found to be within the bounding box of the closed path, is stored for later analysis.

The program will run a detect hole algorithm in order to locate all of the top level holes for a particular closed path. The program will run another algorithm that will detect which block label belongs to the closed path (as there can be many block labels contained in one closed path). These algorithms are detailed in another section. 

Typically speaking, steps 2 and 3 can be performed at the same time. In Omni-FEM, this is the case, when the faces are being created, the program is adding the edges to the GMSH model and storing the edges in their appropriate vectors. For adding faces to the GMSH model, the vector is a vector of a vectors and is structured as such: the first vector is a vector of GEdges that makes up the actual closed path. Aftwards, the vectors are a vector of GEdges denoting the holes of the face. Remember that only the top level hole needs to be added and two holes are not allowed to share common edges.

When adding an edge to the GMSH model, the program gets the tag numbers of the two nodes connecting the line and from there obtains the corresponding GVertex pointer from the GMSH model. If the line is an arc, Omni-FEM will add another GVertex at the center of the arc. The program will then pass the pointers for the start and end nodes into the corresponding line function (Omni-FEM will pass the center GVertex into the corresponding arc function).

# Geometry Algorithms Overview

This section provides an overview of the geometry algorithms that Omni-FEM used in order to construct the GMSH geometry.

## Hole Detection Algorithm

The goal of the hole detection algorithm is to locate all of the top level holes within a closed path/face. The top level hole is defined as follows. If there exists a hole within a hole within a hole (within n number holes), then the top level hole would be the very first hole. Only this hole needs to be define, everything else underneath will be ignored by the GMSH mesher. Also, two holes are unable to share the same edge

The algorithm is a three part algorithm. First, it will first loop through all of the found closed paths in order to create a master list of the holes that are contained in each closed path by checking it see if the bounding box is contained within the closed path. If so, add the hole to the hole list for the closed path. The next part is to 
loop through all of the holes for each closed path in order to find the hole that is at the top level. If the closed path only contains 1 hole, then that closed path is skipped.

The third part is hole combination. The will go through and check if any 2 holes share the same edge. If so, then the program will recreate a closed path that excludes the common edge, add the new hole to the list of holes, and delete the 2 holes that contained the common edge. In the event that two holes share 2 common edges and if the result of removing the common edges creates two possible closed path, then the algorithm will locate the closed path with the greatest distance. This is a modification of the Closed Path detection algorithm where instead of finding the shortest path, the algorithm will look for the longest path. This case usually occurs for if a hole creates a circular pattern. An example of this would be the stater/rotor in an electrical motor. 

## Block Label Detection Algorithm

The Block Label Detection Algorithm is the simplest algorithm created. First, the program would locate all of the block labels that are within the bounding box of the closed path. If so, the program will check if the label is contained within the closed path by using the winding number algorithm. This will create a master list of the all of the block labels contained within the closed path. Next, the algorithm will check which labels are contained in the holes of the closed face by using the winding number algorithm. If the label is within a hole, then the program will remove the label from the list. This process repeats itself until 1 label is found that is not contained in any of the holes. Once found, the property of that label is transferred to the property data type within the closed path for easy access and the block label is set to a used state and a counter is incremented.

## Winding Number Algorithm

The winding number algorithm is an algorithm that is used in order to determine if a point is contained within a closed path. Typically, this algorithm uses a summation of all of the angles that a point makes with each edge. However, it was discovered that the program could simply check if a point is to the left or right of an edge. In a counter clockwise direction, if a point is to the left of the edge, then the point could be "inside" the closed path. If to the right, then the point could be "outside" the closed path. If the point is to the left of an edge, a counter is incremented, if to the right, the counter is decremented. After checking all of the edges, if the counter is <= 0, the point is said to be outside the closed path. If the counter is > 0, the point is said to be inside the closed path.

## Closed Path Detection Algorithm

The Closed Path Detection Algorithm uses a modified version of the Dijkstra's algorithm for locating the shortest path. Dijkstra's algorithm is used to find the shortest path between two points by associating a cost function to each line that the algorithm can take. In this instance, the cost function would be the distance that the edge traverses. For lines, this would be distance formula. For arcs, this would be the equation of the arc length. 

The algorithm needs a starting edge to start with which would be the first edge in the Omni-FEM edge lists. From there, the algorithm will determine what the shortest path would be in order for the edge to loop back onto itself. The algorithm does this by determining what edges are branches from the last added edge to the path. If there are any branches, then new possible paths are created which are a copy of the current path plus the branch. These other paths are added to a master list which the program iterates over. If the path loops back on itself and it loops back at a point other then the starting edge, this path is invalid and removed from the list. 

Once a closed path is found (which occurs when one of the branches is the starting edge), the program will check if the total distance is less then a "found path" or if the distance of the "found path" is equal to 0. If the distance is equal to zero, then this means that a path has yet to be "found" which would be a path that is a closed path. If a found closed path's distance is less then the distance for the "found path", then the program will set the found closed path equal to the "found path" and remove it from the list. If the distance is greater then or equal to, the algorithm will simply remove the found closed path from the list. 

This process continues until the size of the list is equal to 0. Once done, the algorithm will return the "found path". The program will then loop through the found path and set all of the edges to be visited so that when the algorithm runs again, it will not choose the edges that are already in a path again as the starting edge. The program will also increment a counter. This process repeats itself until all edges are visited.

Now, there may be some instance where the path that is found does not form a closed path and it is the only path that is found. In this case, the algorithm will return the partial path and the program will perform a check on the path to see if it is a closed path or not. If so, then the path will be added to the master list. If not a closed path, then the path will not be added to the master list and an error message will be logged. In either case, all edges of the path are marked as visited.

## Forgotten Label Algorithm

In some instances, the program will miss a block label and there exists a block label that is not assigned to a closed path even though it is within the geometry model. For example, the air gap between the stater and rotor of an electrical motor.

The program will check to see if the counter of used block labels is >= the size of the block label list. If not, then this means that a label was not used and this there exists a closed path that the Closed Path Algorithm was unable to detect.

# Setting GMSH Settings

Settings
