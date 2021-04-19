DirectX 12 renderer that abstracts rendering out of the game entirely through a RenderComponent. Following the Microsoft Mini Engine examples and source code, we have included an abstracted rendering context with graphics and compute implementations, various buffer implementations, pipeline state and other DirectX object abstractions, and support for lower DirectX feature tiers (ie. support for machines that can only support DirectX 11). 

Check out the code examples below!

```c++

m_particleBuffer[0].Create("Particle Buffer", kMaxParticles, sizeof(ParticleSimulationData));
m_particleBuffer[1].Create("Particle Buffer", kMaxParticles, sizeof(ParticleSimulationData));

__declspec(align(16)) UINT dispatchIndirectData[3] = { 0, 1, 1 };
m_dispatchArgsBuffer.Create("Dispatch Args Buffer", 1, sizeof(D3D12_DISPATCH_ARGUMENTS), dispatchIndirectData);

[...]

m_colourPSO.SetRootSignature(m_rootSig);
m_colourPSO.SetRasterizerState(DXGraphics::rasterDesc);
m_colourPSO.SetBlendState(DXGraphics::alphaBlend);
m_colourPSO.SetDepthStencilState(DXGraphics::depthReadWrite);
m_colourPSO.SetInputLayout(_countof(verts), verts);
m_colourPSO.SetPrimitiveTopologyType(D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE);

[...]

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