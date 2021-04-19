Custom navigation meshes can be created for single-layer, flat scenes with predetermined obstacles. Navigation meshes are created using a multistep process, starting with creating a binary grid from the received scene data, then by using a marching squares algorithm to generate contour lines, reducing those contour lines via the Ramer-Douglas-Peucker point reduction algorithm, using an open source API for Delauney triangulation, culling obscured triangles, generating navigation data for pathfinding, and finally generating a mesh for the navigation mesh.

```c++

std::vector<Collider2D> obstacles;

[...] // convert objects into collider2Ds

Plane groundPlane;
groundPlane.min = Vector3(-20.0f, 0.0f, -20.0f);
groundPlane.max = Vector3(20.0f, 0.0f, 20.0f);
groundPlane.normal = Vector3(kYUnitVector);

NavMeshManager::GenerateNavMesh(0.25f, groundPlane, obstacles); // cellsize, groundplane, obstacles list

```

[Return](https://github.com/azgame/Odeum/wiki)