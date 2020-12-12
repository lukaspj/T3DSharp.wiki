I'm gonna try to write this page in a way that might serve as a guide for other language implementations.

When you want to interface with the engine there are two very different processes. Calling from the engine and out, and from outside and into the engine. Calling into the engine is significantly simpler than calling out.

## Using T3D as a dll?
For simplicity the C# implementation uses T3D as a .dll such that dotnet engine serves as the host. This is mostly to avoid having to compile the dotnet runtime into the engine, as such it significantly simplifies the C# implementation. This probably wouldn't be the case for something like Lua, thus you might very well want to do that differently. Most of this guide applies either way.

## Calling into the engine
Each `DefineEngineFunction` and `DefineEngineMethod` exposes C-Interface method alongside it's C++ definition. These are great for simplifying the communication with the engine.

C# can access these via p/Invokes [example](https://github.com/lukaspj/T3DSharp/blob/master/T3DSharpFramework/Generated/Classes/Sim/ParticleEmitterNode.cs#L94-L107), and it's fairly straightforward. However there are a looooot of classes, functions and methods in the engine and it can be a daunting task writing a library and keeping it up-to-date. I use the [T3DSharpGenerator](https://github.com/lukaspj/T3DSharp/tree/master/T3DSharpGenerator) to generate this library, complete with class-hierarchies, function-documentation and more.

If you are looking to write a generator for your own language, you could just replace the last steps in the generator: https://github.com/lukaspj/T3DSharp/blob/master/T3DSharpGenerator/Program.cs#L99-L122 then you don't have to worry about parsing the EngineAPI export XML file.

## Calling out of the engine
In Torque3D you can find a couple of [CInterface files](https://github.com/TorqueGameEngines/Torque3D/tree/Preview4_0/Engine/source/cinterface), the `SetCallbacks` function is all you really need to hook into the Console: https://github.com/TorqueGameEngines/Torque3D/blob/Preview4_0/Engine/source/cinterface/cinterface.cpp#L91-L96

With that you can set function pointers to your own "Console" implementation for your language. You can see an example of that in this repo [here](https://github.com/lukaspj/T3DSharp/blob/master/T3DSharpFramework/Interop/Torque3D.cs)