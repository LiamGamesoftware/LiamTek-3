# **LiamTek 3**

## **The next generation of browser game development**

# **LIAMTEK 3**

## Closest to Console.

Open source

2D + 3D

HTML5 / WebGPU

Windows editor

Created by Liam Games · Project extension: .lt3 · CC0 1.0 Universal

LiamTek 3 is an ambitious attempt to challenge one of the biggest limitations of browser-based gaming: the perception that browser games must sacrifice substantial graphical quality, technical complexity, and overall presentation to run inside a web browser.

Rather than treating the browser as a platform for small games, demonstrations, and simplified experiences, LiamTek 3 treats it as a legitimate destination for full-fledged indie and AA games.

Its philosophy is straightforward:

**The player shouldn't have to know they're playing a browser game.**

LiamTek 3 is intended to give developers the tools to create experiences that feel much closer to traditional PC and console games, while retaining the accessibility of a browser-based distribution model.

It is not simply a renderer, a level editor, or a collection of JavaScript libraries. The goal is to build an entire development environment around the idea of making sophisticated 2D and 3D games that can be deployed to the browser without requiring players to install a traditional game.

# **1. The philosophy: Closest to Console**

The phrase **Closest to Console** is the central identity of LiamTek 3.

It describes a development philosophy rather than a promise that every game will literally achieve the performance or graphical fidelity of a console.

Traditionally, browser games have been associated with:

- Simple 2D experiences.
- Lightweight 3D demonstrations.
- Low-poly environments.
- Limited physics and interaction.
- Basic lighting and shadows.
- Short experiences designed around quick loading.
- Games that prioritize accessibility over technical ambition.

This isn't because browsers are inherently incapable of rendering sophisticated games. Modern browsers have access to increasingly capable graphics APIs, hardware acceleration, WebAssembly, and powerful JavaScript execution environments.

The problem is that developers often have to assemble these technologies themselves, work around browser limitations, and build optimization systems that traditional engines already provide.

LiamTek 3 wants to remove much of that burden.

Instead of asking developers to build an entire rendering and optimization pipeline around browser limitations, the engine should provide the necessary systems as part of its standard workflow.

The developer makes the game. LiamTek 3 handles the difficult technical work required to get it running efficiently.

### **The intended experience**

Imagine opening a browser game and encountering:

- A detailed 3D environment with physically based materials.
- Proper baked indirect lighting.
- Reflective surfaces using environment probes.
- Spatial audio that responds to the player's position.
- Complex physics interactions.
- Large environments with optimized geometry.
- Sophisticated visual scripting.
- High-quality textures and models.
- Smooth performance across different hardware configurations.

The player simply opens a webpage.

No launcher. No installation. No conventional desktop executable required.

That's the experience LiamTek 3 is trying to make practical.

# **2. The engine's identity and technological foundation**

LiamTek 3 is designed around a hybrid architecture.

It combines the accessibility of web technologies with the structure and workflows of established game engines.

| Component        | Technology        | Purpose                         |
| ---------------- | ----------------- | ------------------------------- |
| Desktop editor   | Electron or Tauri | Windows development environment |
| Programming      | TypeScript        | Engine and editor logic         |
| Rendering        | Three.js          | 2D and 3D rendering foundation  |
| Physics          | Rapier WASM       | 2D and 3D physics simulation    |
| Architecture     | ECS               | Entity and component management |
| Visual scripting | Node/block system | Accessible game logic           |
| Export           | HTML5 / WebGPU    | Browser distribution            |
| Project format   | `.lt3`            | LiamTek project identification  |

The important distinction is that LiamTek 3 isn't trying to invent every underlying technology.

It is integrating established technologies into a cohesive engine.

This is a sensible direction for a small development operation. Instead of spending years writing an entirely custom renderer, physics engine, and programming language, LiamTek 3 can focus its development effort on the systems that make it unique.

### **The desktop editor**

The editor is the developer's primary workspace.

It should feel like a conventional game engine rather than a web development environment.

The developer opens a `.lt3` project, imports assets, constructs a level, edits objects, configures lighting, and tests the game.

The fact that the editor itself is built using web technologies should be mostly invisible to the developer.

### **The ECS architecture**

LiamTek 3 uses an Entity Component System architecture.

In simple terms:

- **Entities** are objects in the game.
- **Components** describe what those objects contain.
- **Systems** determine how those components behave.

For example, a basic player entity could contain:

| Component    | Responsibility                     |
| ------------ | ---------------------------------- |
| Transform    | Position, rotation, scale          |
| Mesh         | 3D model and rendering information |
| PhysicsBody  | Physical movement and collision    |
| AudioSource  | Sound playback                     |
| VisualScript | Custom gameplay logic              |

This allows objects to be constructed from reusable pieces rather than requiring every object to have its own custom class.

It also gives LiamTek 3 a foundation for supporting both 2D and 3D objects within the same project.


## **3.2 Baked lighting and lightmaps**

One of the biggest decisions in LiamTek 3's design is its emphasis on baked lighting.

Rather than calculating all indirect lighting continuously while the game is running, the engine can calculate much of it beforehand.

This is particularly useful for games with relatively static environments.

For example, imagine a developer building a school hallway.

The developer places:

- Ceiling lights.
- Windows.
- Doors.
- Furniture.
- Walls.
- Floors.

The lighting baker calculates how light interacts with the environment.

It then stores the resulting lighting information in lightmaps, which can be used when the game is running.

The result is that the game can display convincing indirect illumination without repeatedly performing the full calculation.

**Why this matters:**

A browser game running on a low-end laptop has a limited performance budget. Spending less time calculating expensive lighting effects means more resources are available for gameplay, physics, and rendering.

LiamTek 3 should include:

- Lightmap UV generation or validation.
- Static and baked light classification.
- Lightmap resolution controls.
- Lightmap atlasing.
- Indirect illumination.
- Ambient occlusion baking.
- Lightmap compression.
- A rebake system when geometry or lighting changes.

A particularly useful feature would be automatic lightmap resolution based on object importance and surface area.

Developers shouldn't have to manually optimize every single object.

## **3.3 Light probes**

Lightmaps work well for static geometry, but dynamic objects introduce another problem.

A moving character cannot simply use the lighting baked onto the floor or walls.

This is where light probes become useful.


LiamTek 3 should support strategically placed probes that capture the surrounding lighting environment.

Dynamic objects can sample these probes to receive approximate indirect illumination.

For example:

A player walks from a bright outdoor area into a dark classroom.

Instead of remaining unnaturally bright, the character can adapt to the lighting conditions of the classroom.

This creates a more cohesive visual experience without requiring expensive real-time global illumination.

## **3.4 Parallax cubemap reflection probes**

Reflection probes provide another important piece of the rendering pipeline.

They capture the surrounding environment and use that information to approximate reflections on nearby surfaces.

LiamTek 3 specifically aims to support parallax-corrected cubemap reflections.

This is useful for enclosed environments.

A normal cubemap reflection can look incorrect because it assumes the environment surrounds the object infinitely.

Parallax correction accounts for the probe's position within a defined volume, making reflections appear more consistent with the actual room.

Potential applications include:

- Polished floors.
- Metal surfaces.
- Glass-like materials.
- Vehicles.
- Interior environments.
- Reflective industrial machinery.

This is a practical alternative to requiring expensive real-time planar reflections everywhere.

## **3.5 HDRI sky and environment lighting**



The engine should support HDRI-based environment lighting.

An HDRI provides high-dynamic-range environmental information that can be used for:

- Sky rendering.
- Ambient illumination.
- Environment reflections.
- Material lighting.
- Scene atmosphere.

Developers should be able to load an HDRI and configure its intensity, rotation, exposure, and contribution to the scene.

Combined with PBR and reflection probes, this provides a strong visual foundation.

# **4. The Ultra-to-Potato scalability system**


This is one of the most interesting parts of the LiamTek 3 concept.

The engine isn't exclusively targeting powerful gaming computers.

It is targeting the browser, which means it must accommodate a massive range of hardware.

A game running on an RTX 3060 should be able to look considerably different from the same game running on an old school laptop.

But both should be able to play it.

LiamTek 3's proposed solution is a quality system ranging from Ultra to Potato.

**ULTRA**

Maximum quality

High-quality materials, high-resolution lightmaps, detailed LODs, expensive post-processing and enhanced reflections.

**HIGH**

High fidelity

Reduced rendering costs, moderate reflection quality, optimized textures and balanced lighting.

**MEDIUM**

Balanced

Lower shadow resolution, reduced effects, more aggressive LOD switching and simplified reflections.

**LOW**

Performance

Simplified materials, reduced draw calls, lower resolution textures and limited visual effects.

**POTATO**

Minimum requirements

Minimal post-processing, aggressive LOD, reduced rendering resolution, simple lighting and heavily compressed assets.

The important thing is that these aren't five separate versions of a game.

They're five configurations of the same game.

## **4.1 Automatic LOD**

Level of Detail automatically changes the complexity of objects based on their distance from the camera.

For example:

- An object close to the player uses its highest-quality mesh.
- An object further away uses a simplified mesh.
- An object extremely far away uses a very low-detail representation or is removed from rendering.

This can significantly reduce GPU workload.

LiamTek 3 should ideally support automatic LOD generation during asset importing, with manual overrides for developers.

## **4.2 Frustum and occlusion culling**

These systems prevent the engine from wasting resources rendering things the player cannot see.

**Frustum culling:** Objects outside the camera's view are not rendered.

**Occlusion culling:** Objects hidden behind other objects can be excluded from rendering.

Imagine standing in a large building.

You don't need to render every room behind every wall.

If the player is standing in a hallway, the engine should prioritize the visible hallway and the objects that can actually be seen.

For a browser game, this can be extremely important.

## **4.3 GPU instancing**

Imagine a forest containing 5,000 trees.

Without instancing, the engine may have to submit many separate rendering operations for those trees.

With GPU instancing, objects sharing compatible geometry and materials can be rendered together using instanced drawing.

This can reduce CPU overhead and improve rendering efficiency.

It is particularly valuable for:

- Trees.
- Grass.
- Rocks.
- Streetlights.
- Repeated architectural elements.
- Large collections of props.

## **4.4 KTX2 and Basis texture compression**

Texture memory is one of the major concerns when building browser games.

LiamTek 3 should support KTX2 textures with Basis Universal transcoding.

The advantage is that textures can be delivered in a compressed format and transcoded into GPU-friendly formats supported by the player's hardware.

This reduces download size and can reduce memory consumption.

It is especially important for games with large environments and many materials.

## **4.5 Dynamic resolution**

Dynamic resolution allows the engine to reduce internal rendering resolution when performance drops.

For example:

A game normally renders at 1920 × 1080.

When performance becomes unstable, it might temporarily render at a lower internal resolution while maintaining the same display dimensions.

This helps preserve frame rate without immediately forcing the player to manually change settings.

### **The bigger picture**

The Ultra-to-Potato system is more than a graphics menu.

It is an engine-wide optimization philosophy.

Developers should be able to establish sensible defaults, override individual settings, and let the engine automatically select an appropriate configuration based on hardware capabilities.

# **5. Level design: The Source influence**

LiamTek 3 has an interesting influence that separates it from a conventional web game engine: Source.

More specifically, it takes inspiration from the way Valve's older development tools approached level construction.

This isn't about copying Source's rendering technology or building a Source-engine clone.

It's about adopting a practical philosophy of level design.

**The developer should be able to build a level quickly, directly, and spatially.**

## **5.1 BSP and blockout brushes**

LiamTek 3 should have a brush-based level construction system.

Instead of requiring every wall, floor, ceiling, and room to be created in Blender and imported, developers can construct basic environments directly in the editor.

A developer could:

1. Create a cube brush.
2. Scale it into a wall.
3. Duplicate it.
4. Create a floor.
5. Cut out doorways.
6. Add entities and triggers.
7. Replace the blockout with finished models later.

This is particularly useful for prototyping and building environments quickly.

LiamTek 3 should distinguish between blockout geometry and production assets.

Brushes are useful for quickly constructing a level, but detailed environments should still be built using proper imported meshes.

## **5.2 Entity I/O**

Another interesting Source-inspired feature is Entity I/O.

In Source, entities can communicate with each other through inputs, outputs, and events.

LiamTek 3 could use a similar system.

For example:

```

Button
  └── OnPressed
        └── Door.Open

Door
  └── OnOpened
        └── Light.TurnOn

Light
  └── OnTurnedOn
        └── Sound.Play

```

This makes environmental interactions easier to construct without writing large amounts of code.

A button opens a door. The door triggers a light. The light plays a sound.

The developer can build small gameplay interactions by connecting entities together.

This would work especially well alongside visual scripting.

## **5.3 Native BSP and VMF importing**


One of LiamTek 3's more unusual features is native support for importing `.bsp` and `.vmf` files.

This is particularly interesting because LiamTek 3 isn't actually based on Quake, GoldSrc, or Source.

Instead, it treats these formats as additional level-import options.

The intention is to make it easy to bring existing maps into LiamTek 3 and explore them.

However, the importer has a deliberately limited scope.

It doesn't need to reproduce the original game's entire rendering pipeline.

### **What the importer actually needs to do**

**1. Read the map geometry.**

Extract the geometry necessary to reconstruct the map's basic structure.

**2. Preserve object placement.**

Maintain the positions and rotations of props and other relevant placed objects.

**3. Discard original materials and textures.**

The imported environment doesn't need to retain the original Source materials, shaders, or textures.

**4. Replace props through a selection step.**

This is an especially useful idea.

Imagine importing a Source map containing 200 prop instances.

The importer identifies that 40 of those instances use a particular original prop.

Instead of importing the original mesh, LiamTek 3 asks the developer to choose a replacement model.


The developer selects a LiamTek-compatible model.

Every matching instance is then replaced with that model while retaining its original placement information.

For example:

| Original map object   | Replacement         |
| --------------------- | ------------------- |
| Original wooden crate | LiamTek crate       |
| Original chair        | LiamTek chair       |
| Original streetlight  | LiamTek streetlight |
| Original barrel       | LiamTek barrel      |

This is effectively a bulk prop-replacement system.

It could make importing older Source maps significantly easier.

### **Why this feature is interesting**

It gives LiamTek 3 access to a huge ecosystem of existing community-made maps, without requiring the engine to reproduce the original games.

It also makes the engine a useful environment for experimentation.

A developer could import an old map, replace its props, apply new materials, configure lighting, and start experimenting with a completely different game.

There are some technical boundaries worth establishing:

- VMF is primarily a map-source format, while BSP is a compiled format with different structures depending on its game branch.
- Different BSP versions require different parsers.
- Displacements, brush geometry, embedded models, and entity data may need separate handling.
- The importer must triangulate and reconstruct geometry, rather than simply assuming all map surfaces are already renderable meshes.

The smartest approach would be to support specific Source/GoldSrc/Quake format versions explicitly instead of claiming universal BSP compatibility immediately.

# **6. Visual scripting: Unreal's accessibility**

LiamTek 3 wants to combine the accessibility of visual scripting with the performance and flexibility of a web-based engine.

This is important because its target audience shouldn't be restricted to experienced programmers.

The visual scripting system should be one of the engine's primary development tools.

## **6.1 Node-based programming**

Instead of writing everything in TypeScript, developers construct gameplay logic using connected nodes.

For example, a basic interaction:

```

[Player Enters Trigger]
          |
          v
   [Check Condition]
          |
          v
     [Is Enabled?]
          |
          v
      [Open Door]
          |
          v
    [Play Animation]
          |
          v
      [Play Sound]

```

A developer can construct this interaction without writing the underlying code.

The system should include:

- Events.
- Variables.
- Branches.
- Loops.
- Functions.
- Mathematical operations.
- Object references.
- Physics events.
- Collision events.
- Audio controls.
- Animation controls.
- Scene management.
- Custom functions.

## **6.2 Compile visual scripts into JavaScript**

One of the most important technical decisions is that visual scripting shouldn't necessarily execute as a completely separate runtime.

Instead, the node graph should be compiled into JavaScript.

This provides several benefits:

- Less runtime interpretation overhead.
- A relatively simple HTML5 export pipeline.
- Compatibility with the existing TypeScript/JavaScript ecosystem.
- Potential code optimization.
- Easier integration with the ECS architecture.

The engine could compile a visual script into an intermediate representation before generating JavaScript.

That would also make debugging easier because the engine could map generated code back to the original nodes.

## **6.3 The hybrid development model**

The strongest approach is to support both visual scripting and traditional programming.

A developer could create most gameplay logic visually while writing custom TypeScript systems when necessary.

For example:

- Visual scripting handles doors, triggers, pickups, and interactions.
- TypeScript handles advanced procedural generation.
- Visual scripting calls custom TypeScript functions.
- TypeScript can trigger visual-script events.

This prevents the visual scripting system from becoming a limitation as projects become more sophisticated.

# **7. The asset pipeline and prefab system**

LiamTek 3 should make importing and organizing assets straightforward.

The developer shouldn't have to manually configure every file before using it.

## **7.1 Drag-and-drop asset importing**

The intended supported formats include:

| Asset     | Formats        |
| --------- | -------------- |
| 3D models | GLTF, GLB, OBJ |
| Images    | PNG, JPG, WEBP |
| Audio     | MP3, WAV, OGG  |

When an asset is imported, the engine should automatically identify its type and make it available in the asset browser.

For 3D models, it should also provide import settings such as:

- Scale.
- Mesh optimization.
- Normal generation.
- Material handling.
- Collision generation.
- LOD generation.
- Texture processing.

## **7.2 Prefabs**

The `.prefab` system is intended to make reusable objects easy to create.

A prefab is essentially a saved object configuration that can be instantiated multiple times.

For example, a developer creates a door containing:

- A mesh.
- A transform.
- A collision body.
- An audio source.
- An animation.
- A visual script.

They save it as a prefab.

Now the same door can be placed throughout the level.

Changing the original prefab can update its instances, depending on the override rules.

The proposed JSON-based format is particularly suitable for this kind of system because it is easy to inspect, serialize, and integrate with the rest of the engine.

One important detail: the format should support stable asset identifiers and references, not just file paths. Otherwise, moving assets around could break existing prefabs.

## **7.3 The scene hierarchy and inspector**

The editor should provide a familiar workflow.

The hierarchy displays all objects in the current scene.

The inspector displays the components and properties of the selected object.

The viewport allows the developer to manipulate objects using:

- Move gizmos.
- Rotation gizmos.
- Scale gizmos.
- Object selection.
- Multi-selection.
- Grid snapping.
- Rotation snapping.
- Camera navigation.

This is the foundation of a usable editor.

Without a proper viewport and inspector, LiamTek 3 would feel like a programming environment rather than a game engine.

# **8. Audio: Spatial sound**

Audio is often overlooked in browser game engines.

LiamTek 3 intends to provide a dedicated spatial audio manager.

The idea is to make sound behave as though it exists inside the game's 3D world.

For example, a generator running in another room should sound different depending on the player's position.

The audio system should provide:

- 2D audio playback.
- 3D positional audio.
- Distance attenuation.
- Volume and pitch controls.
- Looping.
- Audio buses and mixing.
- Audio asset management.
- Doppler effects where supported.
- Basic environmental audio effects.

A player standing beside a loud machine hears it clearly.

As they walk away, the sound gradually becomes quieter.

As they walk behind a wall, an additional audio occlusion system could reduce its perceived volume or high frequencies.

This helps make the browser experience feel much more like a conventional game.

# **9. The editor: A proper development environment**

The editor is where LiamTek 3's identity becomes visible.

It should have its own visual language, rather than looking like a modified version of another engine.

The desired design is a dark, high-contrast interface with gradient accents.

Its intended layout could look something like this:

## **LIAMTEK 3**

File · Edit · Scene · Project · Build

**HIERARCHY**

Scene

&#x20; World

&#x20; Camera

&#x20; Player

&#x20; Lighting

&#x20; Environment

**3D VIEWPORT**

Scene editing

Perspective

Shaded

**INSPECTOR**

Transform

Position

Rotation

Scale

Components

Mesh

Physics

**ASSET BROWSER**

Models

Materials

Textures

Audio

Scenes

Prefabs

Conceptual editor layout — not an actual screenshot of the implementation.

The main editor should contain:

1. **Viewport:** The main 2D/3D scene workspace.
2. **Hierarchy:** All objects in the current scene.
3. **Inspector:** Properties and components of selected objects.
4. **Asset browser:** Models, textures, materials, audio, and other files.
5. **Scene controls:** Play, pause, stop, and build.
6. **Visual scripting workspace:** A dedicated node editor.
7. **Lighting tools:** Baking and probe management.

## **The Template Hub**

Rather than starting every project from nothing, LiamTek 3 should include a Template Hub.

The initial templates are:

| Template                | Purpose                                                |
| ----------------------- | ------------------------------------------------------ |
| FPS Shooter             | First-person movement, camera, physics and interaction |
| PBR Showcase            | Demonstrates rendering, lighting and materials         |
| 2D/3D Hybrid Platformer | Demonstrates cross-dimensional gameplay                |
| Blank Project           | Completely empty starting point                        |

These templates are important because they demonstrate what the engine can actually do.

They also give new developers something functional to experiment with immediately.

# **10. HTML5 export: The reason LiamTek 3 exists**

Everything ultimately leads back to the export pipeline.

A sophisticated editor is useful, but LiamTek 3's defining feature is its ability to deliver the resulting game directly to the browser.

The intended process:

**LiamTek 3 Editor**

Develop the game on Windows.

**Build Pipeline**

Process assets, compile scripts, optimize resources.

**HTML5 / WebGPU Export**

Generate the deployable browser build.

**Player's Browser**

Open the game through a webpage.

## **What happens during export?**

The export pipeline should handle the technical preparation automatically.

**1. Asset processing**

Convert and compress textures, optimize meshes, prepare audio, and organize resources.

**2. Script compilation**

Compile visual scripts into JavaScript and prepare TypeScript-based runtime code.

**3. Scene processing**

Remove editor-only information, prepare scene data, and optimize object references.

**4. Rendering configuration**

Prepare the renderer for the target browser and available graphics capabilities.

**5. Packaging**

Generate the HTML entry point, JavaScript bundles, WASM files, and game assets.

**6. Deployment**

The resulting files can be hosted on a conventional web server or static hosting service.

The player doesn't need the LiamTek editor.

They just need a compatible browser.

### **WebGPU and WebGL**

One important technical distinction is worth making.

WebGPU should be the primary long-term rendering target, but WebGL2 should remain a fallback where practical.

WebGPU provides a more modern graphics and compute interface, but browser and hardware support cannot be assumed universally.

WebGL2 provides a broader compatibility route, although some advanced features and rendering techniques will need different implementations.

This gives LiamTek 3 a more realistic path toward its goal: maximum quality where possible, reasonable accessibility where necessary.

# **11. The licensing philosophy**

**Creative Commons Zero 1.0 Universal**

CC0 1.0

Public-domain dedication / fallback licence

LiamTek 3 is intended to be released under CC0 1.0 Universal.

This is a particularly interesting choice for a game engine.

Rather than requiring developers to ask permission, pay royalties, or negotiate special licensing arrangements for the engine itself, CC0 is intended to waive the creator's copyright and related rights as far as legally possible.

The philosophy fits the engine's ambition.

Developers should be able to:

- Use LiamTek 3 commercially.
- Modify the engine.
- Distribute their own versions.
- Build proprietary games.
- Incorporate it into their own workflows.
- Share improvements without needing special permission.

One important legal distinction: CC0 on LiamTek 3 does not automatically relicense Three.js, Rapier, Electron, Tauri, or other dependencies. Those retain their own licences, which need to be respected and documented.

The engine's own code and the third-party components should have clearly separated licensing information.

# **12. The intended audience**

LiamTek 3 is designed around indie and AA-scale development.

It isn't necessarily attempting to replace Unreal Engine for massive productions.

Its intended audience is developers who want to create substantial games without needing a heavyweight desktop deployment pipeline.

| Audience                | Why LiamTek 3 matters                                 |
| ----------------------- | ----------------------------------------------------- |
| Indie developers        | More ambitious games without building a custom engine |
| Browser developers      | Access to sophisticated 3D tools                      |
| Small studios           | A relatively lightweight development environment      |
| Hobby developers        | Visual scripting and templates                        |
| Level designers         | Brush-based construction and map importing            |
| Experimental developers | Easy distribution and rapid iteration                 |

The biggest opportunity is arguably developers who want to distribute games through webpages.

A game can be shared through a link.

That is a fundamentally different distribution experience from requiring someone to download and install a game.

# **13. What makes LiamTek 3 different?**

There are plenty of established game engines. LiamTek 3 doesn't need to pretend otherwise.

Its differentiation comes from combining several philosophies into one development environment.

**Unreal Engine influence**

Visual scripting, PBR, professional editor workflows, and high-quality presentation.

**Godot influence**

Lightweight development, accessible workflows, and convenient web deployment.

**Source influence**

Brush-based level construction, Entity I/O, map importing, and practical level design.

**Web technology foundation**

Browser-native distribution, hardware acceleration, WebAssembly, and modern graphics APIs.

The interesting part is that these influences aren't necessarily competing.

They address different problems.

Unreal provides inspiration for the development experience. Godot provides inspiration for accessibility. Source provides inspiration for level construction. Web technologies provide the deployment platform.

LiamTek 3 attempts to combine these into something purpose-built for browser gaming.

# **14. Development roadmap and production priorities**

Based on the demands and objectives you've outlined, I would divide LiamTek 3's development into several major milestones.

This is important because the engine is ambitious enough that trying to implement every feature simultaneously would make development unnecessarily difficult.

1. **Foundation and architecture**

   First priority
   - Project structure and `.lt3` format.
   - TypeScript engine architecture.
   - ECS implementation.
   - Three.js rendering viewport.
   - Asset loading and management.
   - Basic scene hierarchy and inspector.
   - Windows desktop editor.
2. **Rendering and optimization**
   - PBR material system.
   - HDRI environment lighting.
   - Lightmap baking.
   - Light probes.
   - Cubemap reflection probes.
   - LOD and culling.
   - Texture compression.
   - Ultra-to-Potato quality configurations.
3. **Level construction**
   - BSP-style blockout brushes.
   - Transform gizmos.
   - Entity I/O.
   - Scene management.
   - VMF importer.
   - Supported BSP importers.
   - Bulk model replacement.
4. **Gameplay development**
   - Rapier physics.
   - Visual scripting editor.
   - JavaScript compilation.
   - Prefab serialization.
   - Animation integration.
   - Spatial audio.
   - 2D/3D hybrid gameplay.
5. **Browser export**
   - HTML5 build pipeline.
   - WebGPU renderer.
   - WebGL2 fallback.
   - WASM integration.
   - Resource optimization.
   - Browser compatibility testing.
   - One-click deployment-ready export.
6. **Templates and production readiness**
   - Template Hub.
   - FPS template.
   - PBR showcase.
   - 2D/3D platformer.
   - Blank project.
   - Documentation.
   - Performance benchmarks.
   - Example games.

## **One particularly important recommendation: build a complete vertical slice**

Before attempting to finish the entire engine, build one small but complete game inside it.

For example, a simple first-person environment:

- A player that can walk and jump.
- A small 3D environment.
- A working door.
- A button that opens the door.
- Spatial audio.
- Baked lighting.
- PBR materials.
- A working browser export.

Then test it on both a powerful gaming PC and a low-end laptop.

This single project would test almost every major part of LiamTek 3's architecture.

It would also give Liam Games an actual demonstration of what the engine can accomplish.

# **15. The biggest technical challenges**

I think LiamTek 3 has a compelling direction, but there are a few things that deserve special attention.

| Challenge             | Why it matters                                                          |
| --------------------- | ----------------------------------------------------------------------- |
| Browser memory limits | Large games can consume too much memory.                                |
| WebGPU compatibility  | Not every browser or device supports it equally.                        |
| Lighting baking       | A reliable baker is a substantial engineering project.                  |
| Visual scripting      | A good node editor requires considerable tooling.                       |
| Asset processing      | Large models and textures can make exports enormous.                    |
| ECS integration       | Rendering, physics, audio and scripting must agree on object ownership. |
| Editor performance    | The editor must remain responsive even with complex scenes.             |
| Browser audio         | Audio behavior and available capabilities vary across browsers.         |

There is also an important distinction between what the engine can theoretically support and what it can reliably deliver.

For instance, using Three.js doesn't automatically provide a complete Unreal-style renderer. Using Rapier doesn't automatically provide a complete game engine physics workflow. Using WebGPU doesn't automatically guarantee console-quality performance.

Those systems need substantial integration and engineering.

**The rendering pipeline is probably the most technically demanding part of the entire project.**

I would also be careful about making the lightmap baker an early dependency. A basic working editor and browser runtime are more valuable initially than an unfinished advanced lighting system.

# **16. The bigger vision: LiamTek as a browser gaming platform**

I think the most interesting thing about LiamTek 3 isn't actually its rendering technology.

It's the distribution model it's trying to enable.

Traditional PC game development and browser game development have historically occupied different spaces.

PC games can be enormous, sophisticated productions. Browser games are incredibly accessible, but historically have been associated with smaller experiences.

LiamTek 3 is trying to bridge that gap.

Imagine a future where:

- An indie developer creates a 3D FPS.
- Another developer creates a 2D/3D hybrid platformer.
- Someone creates a detailed driving game.
- Someone else creates a multiplayer social experience.
- All of them are distributed through webpages.
- All of them use the same engine.

The player doesn't need to understand the engine, install it, or configure it.

They simply open a link.

This could be particularly interesting for school communities, indie developers, small studios, and independent game creators who want their work to be immediately accessible.

And for Liam Games, it provides something beyond another game development tool: an opportunity to build its own development ecosystem.

# **17. Final assessment**

# **LiamTek 3**

# **Closest to Console.**


**My overall take**

LiamTek 3 is a much more ambitious direction than simply making another lightweight HTML game engine.

It has a defined identity, a technological foundation, a target audience, and a fairly coherent set of design philosophies.

What I particularly like is that the features actually support the same overarching goal.

- PBR makes games look better.
- Baked lighting makes that quality more affordable.
- Probes improve dynamic lighting.
- LOD and culling reduce unnecessary rendering.
- Texture compression reduces memory and download costs.
- Visual scripting makes development accessible.
- Source-inspired tools make level construction practical.
- Browser export makes distribution effortless.

These aren't just random features thrown into an engine.

They form a relatively consistent vision.

**However, I would establish three non-negotiable priorities:**

1. **Performance before visual gimmicks.** A beautiful engine that runs poorly on its intended hardware defeats its purpose.
2. **A complete workflow before feature quantity.** A developer should be able to make and export a small game before the engine has every advanced feature.
3. **Browser compatibility before marketing claims.** Console-inspired quality is a worthwhile ambition, but it needs actual hardware benchmarks to establish what LiamTek 3 can deliver.

One final thing: I think the name and branding are good. LiamTek 3 sounds like an actual software platform rather than a little experimental project. The `.lt3` extension helps establish that identity, too.

And there's something particularly interesting about the fact that this is being developed under Liam Games: a studio originally known for making small, accessible games is now attempting to build the technology to make substantially more sophisticated ones.

**LiamTek 3 isn't just about making browser games. It's about making the browser a serious place to develop and play games.**

That's a vision worth pursuing.
