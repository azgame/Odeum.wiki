DirectX 12 renderer that abstracts rendering out of the game entirely through a RenderComponent. Following the Microsoft Mini Engine examples and source code, we have included an abstracted rendering context with graphics and compute implementations, various buffer implementations, pipeline state and other DirectX object abstractions, and support for lower DirectX feature tiers (ie. support for machines that can only support DirectX 11).

```c++

GraphicsContext& graphics = GraphicsContext::RequestContext(L"Scene Render");

ParticleManager::Get().Update(graphics.GetComputeContext(), deltaTime);

graphics.TransitionResource(DXGraphics::m_presentBuffer, D3D12_RESOURCE_STATE_RENDER_TARGET);
graphics.TransitionResource(DXGraphics::m_sceneDepthBuffer, D3D12_RESOURCE_STATE_DEPTH_WRITE, true);
graphics.ClearColor(DXGraphics::m_presentBuffer);
graphics.ClearDepth(DXGraphics::m_sceneDepthBuffer);

[...]

Model::Mesh& mesh = object->GetModel().GetMesh(meshIndex);
uint32_t vertexStride = object->GetModel().m_vertexStride;
uint32_t indexCount = mesh.indexCount;
uint32_t startIndex = mesh.indexOffset;
uint32_t baseVertex = mesh.vertexOffset;

graphics.SetDynamicConstantBufferView(2, sizeof(object->GetModel().GetMaterial(mesh.materialIndex)), &object->GetModel().GetMaterial(mesh.materialIndex));

graphics.SetDynamicDescriptors(3, 0, 4, object->GetModel().GetSRVs(mesh.materialIndex));

graphics.DrawIndexed(indexCount, startIndex, baseVertex);

```

[Return](https://github.com/azgame/Odeum/wiki)