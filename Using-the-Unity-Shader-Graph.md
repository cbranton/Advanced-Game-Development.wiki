# Shader graph

Unity manual standard shader:
https://docs.unity3d.com/Manual/shader-StandardShader.html 

Github shader graph example library:
https://github.com/UnityTechnologies/ShaderGraph_ExampleLibrary

Unity Connect Intro to Shader Graph event:
https://connect.unity.com/events/shadergraph

Unity Shader Graph Tutorial on YouTube:
https://www.youtube.com/watch?v=wqmKZHD1f0g&list=PLX2vGYjWbI0RyhAsNJg4sLLKgCZsRSim2&index=8

Unreal material editor:
https://docs.unrealengine.com/en-US/Engine/Rendering/Materials/Editor/index.html


## Install

Unity Window > Package Manager
Assets > Create > Shader > one of 3 types of graphs
Double-click to open

## Converting
Hard. Better to create new from template.

Install LDRP or HDRP from Asset Manager. Create an asset Render > Pipeline asset. Edit > Project Settings > Graphics > Scriptable Render thing. May need to set Player > Other Settings > Color Space to linear.

## Example shader graph
Double-click the asset
Right-click to create node. Search and select Fresnel effect.

Use the blackboard to create a color property. Drag onto the workspace.
Create a multiply node to combine color and Fresnel effect.
