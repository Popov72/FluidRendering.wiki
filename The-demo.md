The link to the demo is: https://popov72.github.io/FluidRendering/dist/index.html

The demo itself is comprised of several sub-demos:

![image](https://user-images.githubusercontent.com/4152247/178147456-9557e7de-313a-45d5-a463-d7ff9ba8a3d7.png)

# Particle system

Source code: https://github.com/Popov72/FluidRendering/blob/main/src/scenes/fluidSimulationDemoParticleSystem.ts

It shows how a standard particle system can be rendered as a fluid by simply setting `particleSystem.renderAsFluid = true`.

| Particle system | Same particle system rendered as fluid |
|-----------------|-----------------------------------|
|![image](https://user-images.githubusercontent.com/4152247/178147736-b91a4430-e8a8-4e32-96a6-28fbba721ca1.png)|![image](https://user-images.githubusercontent.com/4152247/178147701-c863445f-2002-4b12-9190-98cd2d61ea1c.png)|

If using the **Generate diffuse texture** setting:

![image](https://user-images.githubusercontent.com/4152247/178147857-9a461e19-60fc-4677-a572-d48f46f59a3e.png)

With the generated diffuse texture being:

![image](https://user-images.githubusercontent.com/4152247/178147869-fc8caa7f-1a22-49f9-819b-880565d7fd70.png)

# Particle custom shape

Source code: https://github.com/Popov72/FluidRendering/blob/main/src/scenes/fluidSimulationDemoParticleCustomShape.ts

Note: can take a little time to load, please wait

This demo is showing how to use `fluidRenderer.addVertexBuffer()` to render the famous Dude as a list of particles and to make the particles fall apart using a simple simulation (NOT a fluid simulation!). Click on the **Start** button to make the particles fall apart.

The particles are generated thanks to the `PointsCloudSystem` class, which is also able to generate vertex colors, so the **Generate diffuse texture** is enabled by default in this demo.

Starting position:

![image](https://user-images.githubusercontent.com/4152247/178148348-547895da-5a15-48a5-b68a-582ae93c1fff.png)

Frame near the end of the demo:

![image](https://user-images.githubusercontent.com/4152247/178148286-85d20edb-5cfa-4ea6-aee5-0c2a481f5b18.png)

# Precomputed particles - rendering only

Source code: https://github.com/Popov72/FluidRendering/blob/main/src/scenes/fluidSimulationDemoPrecomputeRendering.ts

Note: can take a long time to load because there are a lot of big files to download (precomputed particle positions), please wait

This demo displays a precomputed animation of around 80000 particles. The precomputed particle positions are coming from https://github.com/ttnghia/RealTimeFluidRendering/releases/tag/Datasets (**SphereDropGround** dataset).

![image](https://user-images.githubusercontent.com/4152247/178148512-07f8384e-010c-4b95-a182-cc6908ce5c83.png)

# Box, sphere and wall

Source code: https://github.com/Popov72/FluidRendering/blob/main/src/scenes/fluidSimulationDemoBoxSphere.ts

This demo is the first using the [fluid simulator](https://github.com/Popov72/FluidRendering/blob/main/src/scenes/FluidSimulator2/fluidSimulator.ts) to simulate fluid motion. As the simulation is run on the javascript side, only a few thousand particles (at most, depends on your computer power) can be simulated, hence the relative big size of those particles.

The wall and the sphere can be dragged with the mouse. You can also rotate the box using the directional cursor keys (click first on the screen to give focus to the scene!). You can also play with the **Check box bounds** and **Auto rotate box** settings.

![image](https://user-images.githubusercontent.com/4152247/178148733-5032fd3a-b671-41a6-b826-f814e5c523b1.png)

**Check box bounds** unchecked:

![image](https://user-images.githubusercontent.com/4152247/178148757-4b5fe672-97e7-4de0-a51f-c783f7630637.png)

# Height map

Source code: https://github.com/Popov72/FluidRendering/blob/main/src/scenes/fluidSimulationDemoHeightMap.ts

Note: the terrain can take a little time to load, please wait

This demo demonstrates using a height map as a collision object, in addition to the wall and sphere of the previous demo (you can only drag the wall in this demo, as the sphere is moved automatically).

![image](https://user-images.githubusercontent.com/4152247/178148879-128d519b-245a-4b61-9eef-15bbabe99920.png)

Instead of a basic water jet, you can inject particles based on some predefined shapes:

![image](https://user-images.githubusercontent.com/4152247/178148965-b69302fc-9eda-4f5b-87b1-b74a1617e15f.png)

Notes:
* those shapes have been generated offline thanks to [SPlisHSPlasH Volume Sampler](https://splishsplash.readthedocs.io/en/latest/VolumeSampling.html)
* the typical command line (used to generate *Dragon 0.04*): `.\VolumeSampling.exe -i .\Dragon_50k.obj -o Dragon_50k.vtk --viscosity 0.05 -r 0.04 -s "2.5 2.5 2.5"`
* then, [ParaView](https://www.paraview.org/) has been used to load the .vtk file produced by the command line above and to generate the .txt file you can find in `/src/assets/particles/`. For eg: [Dragon 0.04](https://github.com/Popov72/FluidRendering/blob/main/src/assets/particles/dragon_04.txt)

The 0.03 / 0.04 values in the names are the particle sizes used to generate the shapes. The lowest the value the more particles the object has. For eg, *Dragon 0.04* has 4507 particles, but *Dragon 0.03* has 10625. Even on a fast computer, you will likely not run at 60fps when using the 0.03 flavors...

![image](https://user-images.githubusercontent.com/4152247/178149576-3402786d-bfee-40b0-951b-2f4a582a82ba.png)

![image](https://user-images.githubusercontent.com/4152247/178149612-c4cd1369-cf0e-4181-85e1-039f26a66de9.png)

# Glass

Source code: https://github.com/Popov72/FluidRendering/blob/main/src/scenes/fluidSimulationDemoGlass.ts

Note: can take a little time to load, please wait

Nothing really new in this demo except it is using a cut hollow sphere (both for rendering and collision) for the top tip of the glass (you can move the glass by dragging the top tip).

![image](https://user-images.githubusercontent.com/4152247/178149984-629dcbfd-b2cf-4f23-810d-de3156e64565.png)

![image](https://user-images.githubusercontent.com/4152247/178150040-1dd34252-01d2-4839-88f7-ed1df96019ce.png)

# Mesh SDF

Source code: https://github.com/Popov72/FluidRendering/blob/main/src/scenes/fluidSimulationDemoMeshSDF.ts

Note: can take a little time to load, please wait

This one demonstrates the use of a custom mesh as a collision object (both meshes can be moved by dragging with the mouse).

The SDF representation of the mesh is generated offline thanks to [SDFGen](https://github.com/christopherbatty/SDFGen). I have forked my own version to improve a little the .obj loading code and to provide the binary exe file, so that users don't have to compile the project themselves (Windows only): [forked SDFGen](https://github.com/Popov72/SDFGen).

The **Dragon** and **High heels** SDF files used in the demo can be found in the [SDF directory](https://github.com/Popov72/FluidRendering/blob/main/src/assets/sdf/).

![image](https://user-images.githubusercontent.com/4152247/178150627-caef2ed5-0869-415f-9c8c-47ae50805b01.png)

![image](https://user-images.githubusercontent.com/4152247/178150358-a72c4f22-2e94-4320-bd28-80dc693ff980.png)

Note: **High heels** model by cebraVFX found on Sketchfab (https://sketchfab.com/3d-models/high-heels-1561c09fc45349d680e48e3e007b64e0)