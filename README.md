LiamTek 3 seems like it is trying to push browser games further than most people expect. The whole idea is to get closer to console level stuff without forcing players to download anything special. It uses HTML5 and WebGPU along with a windows editor built on something like electron. The project files end in .lt3 and everything is under that CC0 license which means anyone can mess with it or use it however they want.

The main pitch is that players should not even notice they are in a browser. Instead of small quick games the engine aims for proper 2D and 3D experiences that feel more complete. That closest to console line keeps coming up but it is more about the feel than actual console performance every time.

A lot of the rendering side leans on three.js for the graphics base and rapier for physics through wasm. There is an ECS setup so objects are built from separate pieces like transform or physics body rather than one big class each time. Visual scripting is supposed to sit on top so not everyone has to write code directly. The scripts get turned into javascript later which keeps things simple for export.

Baked lighting gets a lot of attention because running everything live would be too heavy on lower end machines. Lightmaps and probes help with indirect light and reflections without constant calculation. Parallax corrected cubemaps are mentioned for making reflections look right in rooms and such. HDRI skies add to the overall lighting too.

The quality slider from ultra down to potato is meant to handle the wide range of hardware that browsers run on. It is not five different games just different settings on the same one. Automatic LOD generation and frustum plus occlusion culling are listed to cut down what actually gets drawn. GPU instancing helps with repeated things like trees or rocks and KTX2 textures keep memory use reasonable.

Level building draws from source engine habits with brush style blockouts so developers can sketch rooms quickly before swapping in final models. Entity I/O lets buttons trigger doors or lights without heavy coding. There is even talk of importing old bsp or vmf files and swapping props in bulk which could let people bring in community maps and rework them.

The editor layout sounds pretty standard with hierarchy inspector viewport and asset browser. Templates like an fps or platformer example are planned to help people start. Export just spits out a folder that works in any modern browser with webgpu preferred but webgl2 as backup.

Audio gets spatial treatment so sounds change based on distance and walls which is often skipped in web stuff. The whole thing stays open so people can build on it without asking permission though the other libraries keep their own rules.

Some parts still feel unclear like how the light baker will actually perform or whether the visual scripting will stay fast once projects grow. The roadmap breaks things into stages starting with core editor and ecs then moving to rendering tools and export. A vertical slice test is suggested early so the team can check if a small game actually runs on both high and low machines.

Overall it looks like an attempt to treat the browser as a real platform instead of a limitation. Whether it hits that console like quality across different hardware remains to be seen but the direction lines up with what the features try to support.
