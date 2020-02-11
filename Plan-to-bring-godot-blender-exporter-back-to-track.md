[godot-blender-exporter](https://github.com/godotengine/godot-blender-exporter) has not been well maintained since Sep. 2019. During the time, Blender went from 2.80-alpha to 2.81 release, Godot had 3.2 released. The addon becomes not compatible with both these two ends and gets unusable. This is the development plan to fix the current issues and get the addon back on track.

### Current Stage of godot-blender-exporter
- Exporting of **Mesh**, **Bone**, **Physics** and **Shape Key** are overall stable
- **Light** is not very usable, due to 
  1. some property mismatches between Godot and Blender
  2. the hardness exporting a CYCLE light. However, looks like most users do not care much about exporting it.
- **Animation** has a lot of issues and is always very tricky to fix. Mainly because the current design is poor. The part of code turning on/off NLA is very error-prone. Besides, the simplest skeleton animation is exported by evaluate frame data (instead of baking), it is fragile and can be easily broken by some animation configuration not covered by this addon
- **Spatial Material**: the current workflow is good enough
- **Shader Material**: 
  - the infrastructure to export Blender CYCLE/EEVEE material to Godot ScriptShader is present (actually I am pretty happy with it). 
  - However, there are still a lot of nodes have not been supported yet and some ShaderNode are not conformed well between Blender and Godot. Better to have some experts on Artistic to improve it. Besides, the approach itself is arguable. The exported ScriptShader is basically not editable by user (hard to read) and some people don't like it. 
  - Until the addon can be made very well to allow a smooth transfer from Blender to Godot, it is not very usable. Another thoughts is to export material as VisualShader, which is more user-friendly. There is some deprecated work about VisualShader and can be picked up anytime. But overall, material should not be prioritized high before animation bugs getting fixed.
- **Regression Tests**: Currently regression testing is done by doing a `diff` between ESCN exported from `HEAD` and a checked-in reference ESCN. It has been useful to catch errors. However, it is too 'sensitive', a different Blender minor version or running on a different platform would break it. It also not friendly for developers, any change made (even correct ones) would break the test and need manually update the reference ESCN.  


### Issues in category
- Animation General: [#281](https://github.com/godotengine/godot-blender-exporter/issues/281)
- Skeleton&Object Animations: [#101](https://github.com/godotengine/godot-blender-exporter/issues/101), [#142](https://github.com/godotengine/godot-blender-exporter/issues/142), [#154](https://github.com/godotengine/godot-blender-exporter/issues/154), [#196](https://github.com/godotengine/godot-blender-exporter/issues/196), [#220](https://github.com/godotengine/godot-blender-exporter/issues/220), [#233](https://github.com/godotengine/godot-blender-exporter/issues/233), [#274](https://github.com/godotengine/godot-blender-exporter/issues/274), [#277](https://github.com/godotengine/godot-blender-exporter/issues/277), [#320](https://github.com/godotengine/godot-blender-exporter/issues/320)
- Skeletons: [#228](https://github.com/godotengine/godot-blender-exporter/issues/228), [#278](https://github.com/godotengine/godot-blender-exporter/issues/278), [#302](https://github.com/godotengine/godot-blender-exporter/issues/302)
- Shape Key: [#305](https://github.com/godotengine/godot-blender-exporter/issues/305)
- Collision Shape: [#312](https://github.com/godotengine/godot-blender-exporter/issues/312)
- Mesh: [#176](https://github.com/godotengine/godot-blender-exporter/issues/176), [#288](https://github.com/godotengine/godot-blender-exporter/issues/288), [#295](https://github.com/godotengine/godot-blender-exporter/issues/295), [#319](https://github.com/godotengine/godot-blender-exporter/issues/319)
- Shader Material: [#171](https://github.com/godotengine/godot-blender-exporter/issues/171), [#279](https://github.com/godotengine/godot-blender-exporter/issues/279)
- Misc: [#286](https://github.com/godotengine/godot-blender-exporter/issues/286), [#292](https://github.com/godotengine/godot-blender-exporter/issues/292), [#293](https://github.com/godotengine/godot-blender-exporter/issues/293), [#311](https://github.com/godotengine/godot-blender-exporter/issues/311)
- Blender 2.81 related: #292 - #302

### Ideas on refactor

- The animation part needs to be redone. Exporting all the animation(action) with baking. 
- Add an isolate module to handle all the accessing of Blender node information. So that even if Blender breaks its python API again in following releases, we don't need to going to every corner to change them.
- Separate exporting into three stages.
  1. 
  2. 
  3.  


### Plan