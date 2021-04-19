Utilizing ImGui to create adjustable and customizable widgets, including displaying engine profiling data, and supports ability to create UI elements for game use.


```c++

ImGui::Begin("Frame Profiling");

ImGui::Text("Frame time: %.2f ms/frame", DXGraphics::GetFrameTime());
ImGui::Text("FPS: %.1f fps", DXGraphics::GetFrameRate());
ImGui::Text("Render Pass frame time: %.2f ms/frame", averageFrameTime);
ImGui::Text("Total Number of Particles: %.0f", averageNumParticles);

ImGui::End();

UIRenderD3DResources();

```

[Return](https://github.com/azgame/Odeum/wiki)