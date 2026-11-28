---
pubDatetime: 2026-11-28T15:00:00+09:00
title: "Mono and IL2CPP: The Editor Always Runs Mono, and Mono Ends at 6.7 LTS"
lang: en
translationKey: unity-mono-il2cpp
featured: false
draft: false
tags:
  - Unity
  - C#
  - IL2CPP
  - Compilation
  - Optimization
description: "I had to decide whether to keep the scripting backend on Mono or switch to IL2CPP, so I followed the manual through it. The decision splits into three steps. The platform decides first; where both work, you trade runtime speed for build cost; and once you pick IL2CPP, the Editor still runs Mono, so verification moves into the build. And Unity has named 6.7 LTS the last release built on Mono."
---

**I went looking into this because I had to decide whether to keep the
scripting backend on Mono or switch to IL2CPP.** The usual answer is one line —
Mono while developing, IL2CPP for release. Mono is JIT, so builds are quick;
IL2CPP is AOT, so it runs faster. That isn't wrong, and the Unity manual points
the same way.

But read the manual from 2022.3 through 6.6 (6000.6) and that one line closes
the decision too early. It is really three steps.

1. **The platform decides first.** Fewer platforms offer a choice than you might
   think, and Android splits by architecture.
2. **Where both work, you trade runtime speed for build cost.** Build cost
   includes not just time and size but **the build machine**.
3. **Choosing IL2CPP changes how you verify.** Switch the backend to IL2CPP and
   the Editor's Play mode still runs on Mono. Problems that only happen under
   IL2CPP only show up in a build.

And the choice itself has a deadline. **Unity has announced 6.7 LTS as the last
release built on Mono, and in October 2026 it shipped a Unity 7.0 alpha with no
Mono in it.**

This post checks those steps in order against three versions of the manual
(2022.3, 6000.0, 6000.6), the scripting API, and two announcements from Unity.

## Table of contents

## Before Choosing: The Difference Is JIT or AOT

The manual's scripting backend overview defines each backend in one sentence.

> Mono is a stable, mature .NET runtime that provides a managed environment for
> the just-in-time (JIT) compilation of your C# code.
>
> IL2CPP is Unity's ahead-of-time (AOT) pipeline that converts C# intermediate
> language (IL) to C++, then compiles to native code.
>
> — [Scripting back ends — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends)

Both compile C# down to IL (intermediate language) the same way. Where they part
is **when** that IL becomes machine code. Mono converts it at runtime, at the
moment it is needed; IL2CPP moves it to C++ at build time and has the platform
compiler convert all of it up front. The IL2CPP introduction lists that build in
five steps.

> 1. The Roslyn C# compiler compiles your application's C# code and any required
>    package code to .NET DLLs (managed assemblies).
> 2. Unity applies managed code stripping. This step can significantly reduce the
>    size of a built application.
> 3. The IL2CPP back end converts all managed assemblies into standard C++ code.
> 4. The C++ compiler compiles the generated C++ code and the runtime part of
>    IL2CPP with a native platform compiler.
> 5. Unity creates either an executable file or a DLL, depending on the platform
>    you target.
>
> — [Introduction to IL2CPP — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/il2cpp-introduction)

Those five steps are where every cost and restriction below comes from. Steps 3
and 4 set the build time and the build machine, and "convert everything up front
at build time" is what creates the limits on reflection and generics.

## The Platform Makes the First Decision

Which platforms let you choose is listed on the 6.6 manual's introduction to
scripting backends.

> Mono is supported on the following platforms:
>
> - Windows x86/x64/Arm64
> - OSX x64/Arm64
> - Linux x64
> - Android Armv7
>
> IL2CPP is supported on all platforms.
>
> Any platform not mentioned in the previous list of Mono-supporting platforms is
> IL2CPP-only. On platforms that support both back ends, Mono is the default.
>
> — [Introduction to scripting back ends — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/intro)

Put as a table:

| Platform                        | What you can choose | Default |
| ------------------------------- | ------------------- | ------- |
| Windows / macOS / Linux desktop | Mono, IL2CPP        | Mono    |
| Android (Armv7)                 | Mono, IL2CPP        | Mono    |
| Android (ARM64)                 | IL2CPP only         | —       |
| iOS, Web, most consoles         | IL2CPP only         | —       |

**Desktop is the only place there is really anything to weigh.** iOS, Web and
consoles have nothing to choose. Android takes two rows because of the Player
settings: the ARM64 box under Target Architectures carries this note.

> **Note**: This property is enabled only when you set **Scripting Backend** to
> **IL2CPP**.
>
> — [Android Player settings — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/platform-specific/android/getting-started/class-player-settings)

**Choosing Mono on Android means shipping 32-bit Armv7 only.** That the default
is Mono does not mean an Android release build can stay on Mono. The default is
only "the value selected when you first open a platform that supports both."

One sentence disappeared between versions here. The 2022.3 Mono page also stated
a restriction in the opposite direction.

> Other platforms support JIT and Mono but not ahead-of-time compilation (AOT),
> and so can't support the IL2CPP backend.
>
> — [Mono overview — Unity 2022.3 Manual](https://docs.unity3d.com/2022.3/Documentation/Manual/Mono.html)

The 6000.0 and 6000.6 IL2CPP introductions do not have that sentence; instead
they say **"IL2CPP is supported on all platforms."** If you remember from the
2022.3 era that "some platforms can't do IL2CPP, so keep Mono around," the
current docs say the opposite. The 6.6 introduction itself warns that this moves
between releases.

> Scripting back end support can change between releases. For the latest
> information, refer to the platform-specific Player settings for your target
> platform and Unity version.
>
> — [Introduction to scripting back ends — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/intro)

## Where Both Work: Trading Runtime Speed for Build Cost

Where both work, as on desktop, there is a real trade to weigh. On one side of
the scale is runtime performance. The Mono page says it of itself.

> It offers fast iteration and good tooling, but has lower runtime performance
> than IL2CPP and isn't aligned with the newest .NET features.
>
> — [Mono scripting back end — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/mono)

The same page's optimization notes add a condition, though — **"in large
codebases."**

> The JIT compilation of Mono means that it can have lower runtime performance and
> longer startup time in large codebases compared to the AOT compilation of
> IL2CPP. Always profile with Unity Profiler to spot GC and JIT hotspots.
>
> — [Mono scripting back end — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/mono)

The docs vouch for the direction — IL2CPP is faster. **They do not give a number
for how much.** Their answer is to measure with the Profiler. So if performance
is why you would move to IL2CPP, profiling the same scene before and after is
what grounds the decision.

The GC does not go on the scale, because it is the same in both. The Mono page
says it uses the Boehm-Demers-Weiser collector, and for IL2CPP a Unity reply from
October 2026 says **"IL2CPP will continue to use the existing Boehm GC for the
foreseeable future."** Switching backends will not make GC spikes go away.

On the other side of the scale is build cost.

> However, the need to include machine code in built applications generally
> increases both the build time and the size of the final built application.
>
> — [Introduction to IL2CPP — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/il2cpp-introduction)

Time and size are the costs you expect. The less known one is **the build
machine**. IL2CPP needs the target platform's native tooling, so
cross-compilation generally does not work.

> This means that cross-compilation is generally not supported and to build an
> IL2CPP Player for a particular target platform you must build from an Editor
> running on the same platform. For example, to build a macOS Player with IL2CPP,
> you must build on macOS. The exception to this is Linux, where building Linux
> Players on other desktop platforms is supported.
>
> — [Introduction to IL2CPP — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/il2cpp-introduction)

A pipeline that builds Windows, macOS and Linux standalones from one Windows
machine works on Mono; on IL2CPP the macOS build needs a Mac of its own. Linux is
the one exception. The IL2CPP module also has to be selected when installing the
Editor (added as a module in Unity Hub). **If you ship to several desktop OSes,
this line can settle the decision before performance does.**

The knob for build time is **IL2CPP Code Generation**, and its names changed.
The 2022.3 manual called the two options **Faster runtime** / **Faster (smaller)
builds**; the manual from 6000.0 on calls them **Optimize for runtime speed** /
**Optimize for code size and build time**. The scripting API enum values are
`OptimizeSpeed` / `OptimizeSize`.

> Il2CppCodeGeneration.OptimizeSpeed generates code that is optimized for runtime
> performance. This is the default and the behavior in previous versions of
> Unity. Il2CppCodeGeneration.OptimizeSize generates code that is optimized for
> build size and iteration. It generates less code and produces a smaller build
> but may have an impact on runtime performance, especially for generic code.
>
> — [PlayerSettings.SetIl2CppCodeGeneration — Unity 6.6 Scripting API](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityeditor/playersettings/setil2cppcodegeneration)

So the scale really has a third position: **IL2CPP + `OptimizeSize`** — running
under IL2CPP's restrictions while waiting less for builds. The cost is that, as
the same page says, it **"generates a universal version of each generic type and
method"**, so every generic takes the universal code path. That cost is covered
in the generics section below.

## Choosing IL2CPP Moves Verification Into the Build

This is what the one-line answer misses most. The Scripting Backend in Player
settings is the backend used for **builds**. The Editor's Play mode does not look
at that field.

> The Unity Editor embeds Mono, so your C# code is managed by Mono and is subject
> to Mono's constraints when running in the Editor's Play mode.
>
> — [Mono scripting back end — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/mono)

Set Scripting Backend to IL2CPP and pressing Play still runs on JIT. So "Mono
while developing, IL2CPP for release" is not really a choice; **it is the default
state**, because what you run in the Editor every day is already Mono. What
choosing IL2CPP actually commits you to is **catching IL2CPP-only problems in
builds.** Those problems are collected on the manual's IL2CPP limitations page.

| Item                                    | What happens under IL2CPP                                            | What the docs say                                                                             |
| --------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `System.Reflection.Emit`                | Cannot be used                                                       | "An AOT platform can't implement any of the methods in the System.Reflection.Emit namespace." |
| The `dynamic` keyword                   | Not supported                                                        | "This keyword requires JIT compilation, which is not possible with IL2CPP."                   |
| `System.Diagnostics.Process`            | Not supported                                                        | "`System.Diagnostics.Process` API methods."                                                   |
| Reflection of `MarshalAs`/`FieldOffset` | No runtime reflection                                                | "It does support these attributes at compile time."                                           |
| Reflection in general                   | **Works.** Code used only through reflection may be stripped, though | "Unity supports reflection on AOT platforms."                                                 |
| Exception filters (`when`)              | Work, but the execution order differs                                | "IL2CPP uses C++ exceptions to implement managed exceptions."                                 |

The reflection row deserves its own note. You often hear "reflection doesn't
work in IL2CPP," but **the docs say it does.** What doesn't work is generating
new code at runtime, as `Reflection.Emit` does; ordinary reflection works as long
as the target code is still in the build. When it isn't, that is the stripping
story from step 2 of the build above.

> Unity supports reflection on AOT platforms. However, if the compiler can't infer
> that the code is used via reflection, the code might not exist at runtime.
>
> — [IL2CPP limitations — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/scripting-restrictions)

The exception filter row is the less known one. If a filter writes to a field,
**when** that write happens differs between Mono and IL2CPP.

> On Mono the field write occurs at filter evaluation time, before entering the
> `catch` block, and in a defined order relative to other filters. On IL2CPP the
> field write might occur at a different time because the filter is simulated.
>
> — [IL2CPP limitations — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/scripting-restrictions)

That is where you get a bug that runs in a fixed order in the Editor (Mono) and
only reorders in an IL2CPP build. The docs' fix is simple: take side effects out
of filters and move state changes into the `catch` block. The example below
shows that shape.

**If you are weighing IL2CPP on desktop, this table is the first list to check.**
If you have code — or a third-party library — that relies on `dynamic` or
`Process`, desktop IL2CPP stops right there.

## Generics Are Only Fast for What the Build Saw

Generics are where the word AOT weighs the most. A JIT can generate the code for
`List<MyStruct>` the first time it is used, but AOT has to know at build time
which instances will be used.

> For generic types and methods, the compiler must determine which generic
> instances are used because different generic instances might require different
> code. For example, the code for `List<int>` is different than the code for
> `List<double>`. However, IL2CPP shares code for usages of reference types, so
> the same code is used for `List<object>` and `List<string>`.
>
> — [IL2CPP limitations — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/scripting-restrictions)

Instances the build never saw — a type made at runtime with `MakeGenericType`, a
generic virtual method call that can't be inferred — **still work.** IL2CPP
generates universal code that runs with any type argument. It is slower, though.

> To support those cases, IL2CPP generates generic code that works with any type
> parameter. However, this code is slower because it can't determine a type's
> size, or whether it's a reference or value type.
>
> — [IL2CPP limitations — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/scripting-restrictions)

This is the same path as the `OptimizeSize` cost in the previous section:
`OptimizeSize` builds **all** generics as this universal code. If you chose
IL2CPP for performance and then leave `OptimizeSize` on for build time, code
heavy in generics gives back part of what you were after.

The docs give three remedies. If the type argument is always a reference type,
add `where T : class` (it falls back to reference-type sharing, with **"no
performance degradation"**). If it is always a value type, add
`where T : struct` (some optimizations apply, but it is still slower). And to
make sure a specific instance is generated, mention the type once inside a
never-called method named `UsedOnlyForAOTCodeGeneration`. That last one is in
the example below too.

## After 6.7 LTS the Options Change

All of that is the Unity 6.x documentation. But the choice itself won't last
long. Unity's announcement (an Official post on Unity Discussions) set out the
end of Mono.

> Unity 6.7 LTS serves as our final release built upon Mono
>
> When we cross the threshold into Unity 7.0, Mono is completely stripped from
> the ecosystem.
>
> — [CoreCLR, Scripting, and Serialization Update - June 2026 — Unity Discussions](https://discussions.unity.com/t/coreclr-scripting-and-serialization-update-june-2026/1723299) (2026-06-16)

The October 5, 2026 announcement shipped the first Unity 7.0 alpha, an Editor
that actually has no Mono in it.

> First off, the first alpha release of Unity 7.0 is available today!
>
> — [CoreCLR, Scripting, and .NET Update, October 2026 — Unity Discussions](https://discussions.unity.com/t/coreclr-scripting-and-net-update-october-2026/1738338) (2026-10-05)

The same post says of the alpha **"we do not recommend this for production
use"**, and that it still targets C# 9 and .NET Standard 2.1. For a 7.0 that
targets .NET 10 and C# 14, the date is **"We cannot commit to a public date
yet."**

**IL2CPP stays.** The same post says **"all platforms are being migrated to an
updated IL2CPP."** So after 7.0 the question is no longer "Mono or IL2CPP" but
"CoreCLR or IL2CPP." For someone choosing now, that means this: **choosing Mono
on 6.x is a choice that holds through 6.7 LTS; choosing IL2CPP is one that
carries on past it.**

The 6.6 manual already has the groundwork in it. The Enter Play Mode settings
page states the default like this.

> By default Unity doesn't reload the scripting domain to reset the application
> state on entering Play mode, but you can configure it to do so.
>
> It's recommended to leave domain reload off to improve development iteration
> speed and prepare for Unity's adoption of the CoreCLR runtime, which doesn't
> have the domain reload concept.
>
> — [Configurable Enter Play Mode — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/code-reload-serialization/code-reload/code-reloading-editor/configurable-enter-play-mode)

The 6000.0 Mono page still reads as if entering Play mode triggers a domain
reload. **The docs do not say which version changed the default.** What I
confirmed goes as far as the 6000.6 docs stating "off by default." Code that
assumes `static` fields reset on every Play may already break on 6.6, and
CoreCLR has no such concept at all.

## Where and Why to Use It

Turn the three steps of the decision into code and you need three things: a
switch that sets the backend per situation, a readout of what you are actually
running on, and code shaped to avoid the IL2CPP-only traps.

### A working example

The first is an editor script that switches the standalone backend and Code
Generation from one menu. It turns the scale's three positions — Mono, IL2CPP
for speed, IL2CPP for build time — into menu items. The `BuildTargetGroup`
overload of `SetScriptingBackend` is Deprecated, so it uses the
`NamedBuildTarget` overload.

```csharp
// Assets/Editor/ScriptingBackendMenu.cs
using UnityEditor;
using UnityEditor.Build;
using UnityEngine;

public static class ScriptingBackendMenu
{
    private const string MenuRoot = "Tools/Scripting Backend/";

    // For fast iteration: JIT, short builds. Cross-building works too.
    [MenuItem(MenuRoot + "Standalone - Mono")]
    private static void UseMono()
    {
        PlayerSettings.SetScriptingBackend(
            NamedBuildTarget.Standalone, ScriptingImplementation.Mono2x);
        Debug.Log("Standalone backend: Mono");
    }

    // For release builds: AOT, runtime speed first (the default).
    [MenuItem(MenuRoot + "Standalone - IL2CPP (runtime speed)")]
    private static void UseIl2CppForRelease()
    {
        SetIl2Cpp(Il2CppCodeGeneration.OptimizeSpeed);
    }

    // For frequent checks under IL2CPP's restrictions: build time and size first.
    [MenuItem(MenuRoot + "Standalone - IL2CPP (build time)")]
    private static void UseIl2CppForIteration()
    {
        SetIl2Cpp(Il2CppCodeGeneration.OptimizeSize);
    }

    private static void SetIl2Cpp(Il2CppCodeGeneration codeGeneration)
    {
        PlayerSettings.SetScriptingBackend(
            NamedBuildTarget.Standalone, ScriptingImplementation.IL2CPP);
        PlayerSettings.SetIl2CppCodeGeneration(
            NamedBuildTarget.Standalone, codeGeneration);
        Debug.Log($"Standalone backend: IL2CPP ({codeGeneration})");
    }
}
```

The second is a component that logs which backend it is running on. In the
Editor it shows, regardless of the setting, that you are on Mono. `ENABLE_MONO`
and `ENABLE_IL2CPP` are listed in the manual's scripting symbol table as
**"Scripting back end #define."**

```csharp
// Assets/Scripts/ScriptingBackendReporter.cs
using UnityEngine;

public sealed class ScriptingBackendReporter : MonoBehaviour
{
#if UNITY_EDITOR
    // Editor Play mode runs on Mono regardless of the Player setting.
    private const string BackendName = "Editor (Mono)";
#elif ENABLE_IL2CPP
    private const string BackendName = "IL2CPP";
#elif ENABLE_MONO
    private const string BackendName = "Mono";
#else
    private const string BackendName = "Unknown";
#endif

    private void Start()
    {
        Debug.Log($"Scripting backend: {BackendName}");
    }
}
```

The third shows the shape that avoids the two traps above — side effects in
exception filters, and generic instances the build can't see. This is a plain C#
class, not a `UnityEngine.Object`, so `?.` is fine here. On a
`UnityEngine.Object` such as a `MonoBehaviour` or `ScriptableObject`, check with
`if (obj != null)` instead of `?.`. (The Korean post's code carries Korean
comments; the comments here are an English rendering. The exception message
inside `UsedOnlyForAOTCodeGeneration` is the manual's own text, kept as-is.)

```csharp
// Assets/Scripts/SaveSlotReader.cs
using System;
using System.Collections.Generic;
using System.IO;

public struct SaveSlot
{
    public int Index;
    public long Timestamp;
}

public sealed class SaveSlotReader
{
    private const int NoError = 0;

    private int _lastErrorCode = NoError;
    private readonly Dictionary<int, SaveSlot> _slots = new Dictionary<int, SaveSlot>();

    public int LastErrorCode => _lastErrorCode;

    public string TryRead(string path, Action<string> onError)
    {
        try
        {
            return File.ReadAllText(path);
        }
        // Avoid: when ((_lastErrorCode = e.HResult) != 0)
        // A field write inside a filter may happen at a different time under IL2CPP.
        catch (IOException e) when (e.HResult != NoError)
        {
            // Change state inside the catch block.
            _lastErrorCode = e.HResult;
            onError?.Invoke(e.Message); // Action is a plain C# object, so ?. is fine
            return null;
        }
    }

    // Constraining to reference types lets IL2CPP use reference-type shared code.
    public static T FirstOrNull<T>(IReadOnlyList<T> items) where T : class
    {
        return items.Count > 0 ? items[0] : null;
    }

    // Never called. It mentions the type once so that IL2CPP puts the
    // Dictionary<int, SaveSlot> specialization into the build.
    public void UsedOnlyForAOTCodeGeneration()
    {
        new Dictionary<int, SaveSlot>();

        throw new InvalidOperationException(
            "This method is used for AOT code generation only. " +
            "Do not call it at runtime.");
    }
}
```

`UsedOnlyForAOTCodeGeneration` follows the name and structure of the manual's
example. The `Dictionary<int, SaveSlot>` in this example is already used
directly in a field initializer, so it is an instance visible at compile time and
the method is not needed for it. You need the method when that type is created
**only through reflection or `MakeGenericType`**. It is here to show the shape.

### How to choose

The three steps of the decision, in one table. Read from the top and stop at the
first row that applies.

| Situation                                             | Choose                  | Why                                                  |
| ----------------------------------------------------- | ----------------------- | ---------------------------------------------------- |
| iOS, Web, consoles                                    | IL2CPP                  | It is the only option                                |
| Android release                                       | IL2CPP                  | The ARM64 box is only enabled under IL2CPP           |
| Desktop, `dynamic` or `Process` is required           | Mono                    | The docs say "use the Mono scripting back end"       |
| Desktop, shipping several OSes from one build machine | Mono                    | IL2CPP must build on the same OS (Linux excepted)    |
| Desktop release, runtime performance matters          | IL2CPP                  | The docs state runtime performance and startup gains |
| Settled on IL2CPP, need to build often to check       | IL2CPP + `OptimizeSize` | Cuts build time and size; switch back before release |
| Any other desktop development build                   | Mono                    | Short builds; it is also the default                 |

The `dynamic`/`Process` row is the last sentence of the IL2CPP limitations page,
word for word.

> For cases where these are required on desktop platforms, use the Mono scripting
> back end.
>
> — [IL2CPP limitations — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/scripting-restrictions)

Every row that picks Mono, though, is **an answer that holds only through 6.7
LTS.** Once 7.0 drops Mono, the desktop answer to the same needs moves to
CoreCLR, and there is no formal documentation yet of what that CoreCLR desktop
player supports. For a project headed past 7.0, running one IL2CPP build now and
checking nothing in the restriction table above trips is preparation that costs
nothing whichever way you go.

### Where not to use it

- **Don't treat passing in the Editor as IL2CPP verification.** The Editor is
  Mono. Reflection, stripping, exception filter and generics problems only
  surface in an IL2CPP build.
- **Don't leave `OptimizeSize` on release builds out of habit.** Every generic
  takes the slow universal path. If it is for iteration, switch back to
  `OptimizeSpeed` before release.
- **Don't leave an Android release build on the default (Mono).** It can't ship
  ARM64.
- **Don't hand an IL2CPP Mac build to a Windows build machine.** It needs an
  Editor on the same OS. Only Linux is excepted.
- **Don't switch on "I heard it's faster" alone.** The docs give no number for
  the difference. Profile the same scene under both backends and decide.
- **Don't rely on domain reload in new code.** The 6.6 docs already default it
  to off, and CoreCLR has no such concept. Code has to reset its own `static`
  state on entering Play mode.

## Summary

- **The difference is JIT versus AOT.** Steps 3 and 4 of the build (conversion
  to C++ and native compilation) create all of IL2CPP's costs and restrictions.
- **The platform makes the first decision.** Only desktop and Android Armv7 let
  you choose, and there the default is Mono. Android ARM64 is only enabled under
  IL2CPP. The 2022.3 docs' sentence about platforms that "can't support" IL2CPP
  became "IL2CPP is supported on all platforms" in the 6000.x docs.
- **Where both work, you trade runtime speed for build cost.** The docs say
  IL2CPP is faster but not by how much. Build cost includes time and size and
  also **a build machine on the same OS**. The GC is the same in both.
- **Choosing IL2CPP moves verification into the build.** The Editor is Mono
  regardless of the setting. `Reflection.Emit`, `dynamic`, exception filter
  ordering and generics the build never saw only show up in builds. Reflection
  itself works under IL2CPP.
- **The Code Generation options were renamed.** 2022.3's Faster runtime / Faster
  (smaller) builds are now Optimize for runtime speed / Optimize for code size
  and build time.
- **Mono ends at Unity 6.7 LTS.** The 7.0 alpha is a CoreCLR Editor with no Mono,
  and IL2CPP stays in an updated form. There is no date yet for the 7.0 release.

---

### References

- [Scripting back ends — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends)
- [Introduction to scripting back ends — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/intro)
- [Mono scripting back end — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/mono)
- [Mono scripting back end — Unity 6.0 Manual](https://docs.unity.com/en-us/engine/6000.0/manual/programming-environment/scripting-backends/mono)
- [Mono overview — Unity 2022.3 Manual](https://docs.unity3d.com/2022.3/Documentation/Manual/Mono.html)
- [Introduction to IL2CPP — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/il2cpp-introduction)
- [Introduction to IL2CPP — Unity 6.0 Manual](https://docs.unity.com/en-us/engine/6000.0/manual/programming-environment/scripting-backends/il2cpp/il2cpp-introduction)
- [IL2CPP — Unity 2022.3 Manual](https://docs.unity3d.com/2022.3/Documentation/Manual/IL2CPP.html)
- [IL2CPP limitations — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/scripting-restrictions)
- [Android Player settings — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/platform-specific/android/getting-started/class-player-settings)
- [Configurable Enter Play Mode — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/code-reload-serialization/code-reload/code-reloading-editor/configurable-enter-play-mode)
- [Unity scripting symbol reference — Unity 6.6 Manual](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/script-compilation/conditional-compilation/scripting-symbol-reference)
- [PlayerSettings.SetScriptingBackend — Unity 6.6 Scripting API](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityeditor/playersettings/setscriptingbackend)
- [ScriptingImplementation — Unity 6.6 Scripting API](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityeditor/scriptingimplementation)
- [PlayerSettings.SetIl2CppCodeGeneration — Unity 6.6 Scripting API](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityeditor/playersettings/setil2cppcodegeneration)
- [Il2CppCodeGeneration — Unity 6.6 Scripting API](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityeditor/build/il2cppcodegeneration)
- [CoreCLR, Scripting, and Serialization Update - June 2026 — Unity Discussions](https://discussions.unity.com/t/coreclr-scripting-and-serialization-update-june-2026/1723299)
- [CoreCLR, Scripting, and .NET Update, October 2026 — Unity Discussions](https://discussions.unity.com/t/coreclr-scripting-and-net-update-october-2026/1738338)

This post did not start from a saved clipping but **from having to choose a
scripting backend.** So instead of an original to correct, it took the one line
you usually hear at that point — "Mono for development, IL2CPP for release" —
held it against the Unity 2022.3, 6000.0 and 6000.6 manuals and Unity's June and
October 2026 announcements, and unpacked it into three steps of a decision and
one deadline. Managed code stripping levels are covered further in
[the Unite Seoul 2025 optimization post](/posts/unite-seoul-2025-optimization/),
and `link.xml` and `[Preserve]` in
[the Newtonsoft Json install post](/posts/unity-newtonsoft-json-install/).
