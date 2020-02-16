[godot-blender-exporter](https://github.com/godotengine/godot-blender-exporter) has not been well maintained since Sep. 2019. During the time, Blender went from 2.80-alpha to 2.81 release, Godot had 3.2 released. The addon becomes not compatible with both these two ends and gets unusable. This is the development plan to fix the current issues and get the addon back on track.

### Current Stage of godot-blender-exporter
- Exporting of **Mesh**, **Bone**, **Physics** and **Shape Key** are overall stable.
- **Light** is not very usable, due to (1) Some property mismatches between Godot and Blender (2)The hardness of exporting a CYCLE light. However, looks like very few users are using this addon to export lights.
- **Animation** has a lot of issues and is always very tricky to fix. There are mainly two reasons:
  1. The part of code turning on/off NLA is over complex and very error-prone.
  2. The simplest skeleton animation is exported by directly evaluating frame data (instead of baking). Baking is only turned on under certain conditions (for example, with IK constraints). Those conditions are not all covered. 
- **Spatial Material**: the current workflow is good.
- **Shader Material**: 
  - The infrastructure to export Blender CYCLE/EEVEE material to Godot ScriptShader is overall good.
  - However, there are still a lot of nodes have not been supported yet and most ShaderNode are not conformed well between Blender and Godot. May need some help from artistic experts to improve it. 
  - Another issue is that ScriptShader is almost impossible for user to edit. Until an almost perfect ScriptShader exporting being done, user may still find it uncomfortable to use.
  - Plan to move on to user-editable VisualShader. (some deprecated work exists)
- **Node**: TODO
- **Regression Tests**: Currently performing regression testing is doing a `diff` between ESCN exported from `HEAD` and a checked-in reference ESCN. It has been useful to catch errors, however, it is too 'sensitive'. A different Blender minor version or running on a different platform would break it. Also it is not easy to use development, as any change (either good or bad change) may break the test and requires a update in the reference ESCN by hand.  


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

- Redo animation exporting. Will export all the animation(action) with baking. Redo `AnimationPlayer` node as well (fix [#281](https://github.com/godotengine/godot-blender-exporter/issues/281)).
- Add wrappers for all the accessed `bpy` objects. Ideally, it will avoid any changes in the main part when Blender changes its python API.
- Separate exporting into three stages.
  1. Build scene tree, filter unexported node based on configs. Build a map from Blender object Godot node
  2. Export each Blender object and data into Godot storage format, then assign to its mapped Godot node
  3. Dump the whole tree into ESCN file
