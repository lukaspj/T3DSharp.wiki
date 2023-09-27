I'm gonna try to write this page in a way that might serve as a guide for other language implementations.

When you want to interface with the engine there are two very different processes. Calling from the engine and out, and from outside and into the engine. Calling into the engine is significantly simpler than calling out.

## Using T3D as a dll?
For simplicity the C# implementation uses T3D as a .dll such that dotnet engine serves as the host. This is mostly to avoid having to compile the dotnet runtime into the engine, as such it significantly simplifies the C# implementation. This probably wouldn't be the case for something like Lua, thus you might very well want to do that differently. Most of this guide applies either way.

## Calling into the engine
Each `DefineEngineFunction` and `DefineEngineMethod` exposes C-Interface method alongside it's C++ definition. These are great for simplifying the communication with the engine.

C# can access these via p/Invokes [example](https://github.com/lukaspj/T3DSharp/blob/master/T3DSharpFramework/Generated/Classes/Sim/ParticleEmitterNode.cs#L94-L107), and it's fairly straightforward. However there are a looooot of classes, functions and methods in the engine and it can be a daunting task writing a library and keeping it up-to-date. I use the [T3DSharpGenerator](https://github.com/lukaspj/T3DSharp/tree/master/T3DSharpGenerator) to generate this library, complete with class-hierarchies, function-documentation and more.

If you are looking to write a generator for your own language, you could just replace the last steps in the generator: https://github.com/lukaspj/T3DSharp/blob/master/T3DSharpGenerator/Program.cs#L99-L122 then you don't have to worry about parsing the EngineAPI export XML file.

## Calling out of the engine
The Console in Torque3D serves as a generic interface between the engine and any scripting language. In order for the engine to call your scripting language, you will have to register all your functions in the Console. In this project, we do that by creating a new Console Module and Runtime (the Runtime is mostly superfluous here, we mostly have it for example sake), we store those in the [source](https://github.com/lukaspj/T3DSharp/tree/master/source) folder. Then we use Reflection in C# to find all relevant functions and add them to the console using the [`csharp_add_function`](https://github.com/lukaspj/T3DSharp/blob/master/source/api.cpp#L10-L19).