---
pubDatetime: 2026-12-03T13:00:00+09:00
title: "Mesh LOD Keeps the Vertex Buffer and Only Shrinks the Indices"
lang: en
translationKey: unity-mesh-lod
featured: false
draft: false
tags:
  - Unity
  - Graphics
  - Rendering
  - Optimization
  - C#
description: "While reading up on ordinary LOD, a related search led to Unity's Mesh LOD introduction page. Mesh LOD does not keep a separate mesh per LOD; it stacks the LODs into the original mesh's index buffer. So the vertex buffer, skinning and materials all stay at LOD0. And the 6000.3 LTS docs carry two limits the 6000.6 page no longer lists."
---

I was reading up on ordinary LOD — the LOD Group kind, where a different mesh is swapped
in at each distance. **Mesh LOD** came up next to it in a related search. I had not seen
the name before, and where I landed was the
[Mesh LOD introduction page](https://docs.unity.com/ko-kr/engine/6000.6/manual/analysis/graphics-performance-profiling/lod/mesh-lod/mesh-lod-introduction)
of the Unity 6000.6 manual. The URL says `ko-kr`, but only the navigation is Korean; the
body is the English original.

It is called LOD, but it does a different job from LOD Group. LOD Group keeps a
**complete** mesh per LOD and swaps which GameObject is drawn. Mesh LOD puts the LODs
inside one mesh and changes **only the range of triangles** it draws. Everything else
follows from that difference.

- The vertex buffer is LOD0's, shared. Memory does not shrink; the index buffer grows.
- A skinned mesh deforms at LOD0 whatever LOD is drawn.
- Materials and renderer settings cannot change per LOD.

The other thing is the version. The page I read was 6000.6, but the project I work in is
on **6000.3 LTS**. Opening the 6000.3 copy of the same page, I found two limits the 6000.6
copy no longer lists. This post is written against 6000.3 LTS and marks where 6000.6
differs.

The steps for actually turning it on are collected under
[Prerequisites](#prerequisites-versions-and-settings) and
[Where and why to use it](#where-and-why-to-use-it).

## Table of contents

## The LODs live inside the mesh

The first paragraph of the introduction is the definition.

> Mesh LOD reduces the number of polygons Unity has to draw and provides automatic
> LOD creation. Mesh LOD creates LODs automatically on model import and stores each
> LOD in the index buffer of the original mesh.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

The key words are **in the index buffer of the original mesh**. The generator page spells
out what that means.

> All LODs reuse the same vertex buffer.
>
> The generator doesn't add any new vertices.
>
> Each subsequent LOD contains approximately half the number of indices as the
> previous one.
>
> — Unity Manual 6000.3, *Mesh LOD generator*

The vertices stay as they are; each LOD only adds another list of triangles joining those
vertices. Each step down roughly halves the index count.

Against LOD Group, it looks like this. The same page puts LOD Group's cost this way.

> With LOD Group, Unity has to store a complete mesh with both the vertex and the
> index buffer for each LOD as well as extra GameObjects and components.
>
> — Unity Manual 6000.3, *Mesh LOD generator*

| | LOD Group | Mesh LOD |
|---|---|---|
| LOD storage | one mesh per LOD (vertices + indices) | inside the original mesh's index buffer |
| Vertex buffer | separate per LOD | LOD0's, shared |
| Object layout | a child GameObject and renderer per LOD | the one renderer, unchanged |
| Making LODs | author each LOD mesh in an external tool | generated automatically on import |
| Per-LOD material | possible | not possible |

The LOD Group column comes from the comparison table on the LOD overview page and from the
LOD Group configuration page.

> Requires manual authoring of each LOD mesh in an external tool.
>
> — Unity Manual 6000.3, *Level of detail (LOD)*, LOD Group row

> Add child GameObjects for the LOD levels you want, each containing the Renderer
> components for that LOD level.
>
> — Unity Manual 6000.3, *Configure LOD Group*

### Memory goes up, not down

"LOD" makes it easy to think of saving memory. What Mesh LOD saves is **the number of
triangles drawn**. Memory goes up a little over the original, and the docs give the
ceiling.

> The maximum increase in size of the original index buffer is 100%.
>
> — Unity Manual 6000.3, *Mesh LOD generator*

Each LOD halves the indices, so all of them together stay under twice the original index
count. That is smaller than LOD Group carrying several extra meshes. But **it is still
more than the original.** The introduction also limits what it reduces to the work of
rendering geometry.

> Unity does not create new GameObjects or components. This means that the Mesh LOD
> feature only optimizes the workload for rendering geometry, and does not provide
> options for configuring material or Mesh Renderer settings for less detailed LODs.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

## Per-vertex cost stays at LOD0

A shared vertex buffer means anything that happens per vertex does not change with the
LOD. The docs point straight at skinned meshes.

> a Skinned Mesh Renderer deforms LOD0 regardless of which LOD index Unity is
> currently using for rendering a mesh.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

A distant character draws fewer triangles, but **skinning still runs over every LOD0
vertex.** If the point of LOD in a crowd scene is to cut skinning cost, Mesh LOD does not
get you there.

Generation carries one more skinned-mesh warning.

> the generator does not take skin weights or blend shape deformations into account
> during the mesh simplification process. As a consequence, the LOD generator may
> remove indices that refer to vertices that are important for the intended mesh
> deformation.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

The generator reduces triangles by shape alone. Vertices that matter for deformation,
around joints for instance, can drop out.

### The minimum size for generation to start

Not every mesh gets LODs.

> The original mesh must have at least 256 triangles for the simplification process
> to start.
>
> — Unity Manual 6000.3, *Mesh LOD generator*

A mesh under 256 triangles gets no LODs even with Generate Mesh LODs ticked. On the
stopping side the docs only say "around 64".

> In most cases the minimum number is around 64.
>
> — Unity Manual 6000.3, *Mesh LOD generator*

Topology is limited too.

> Mesh LOD only supports meshes with triangle topology.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

## On 6000.3, more paths stay at LOD0

The introduction has a list of systems that do no Mesh LOD selection at all. Draw through
one of them and you always get LOD0.

> The following systems do not support Mesh LOD selection. These systems always
> select LOD0 with the Mesh LOD feature.
>
> — Unity Manual 6000.3 / 6000.6, *Introduction to Mesh LOD*

That list differs between versions. I fetched both pages and compared the same spot.

| List entry | 6000.3 | 6000.6 |
|---|---|---|
| Entities Graphics | listed | **absent** |
| Particle System | listed | listed |
| Visual Effect Graph | listed | listed |
| Static batching | listed | listed |
| GPU instancing | listed | **absent** |

Read only the 6000.6 page, as I did, and drop Mesh LOD into a 6000.3 project, and **you walk
past the line saying objects drawn with GPU instancing or Entities Graphics stay at
LOD0.** The docs do not say why those two lines went in 6000.6. Whether support was added
or the page was just tidied cannot be told from the pages alone.

One confusing point, noted here. On 6000.3, cross-fading needs the GPU Resident Drawer
(see Prerequisites below). Yet the GPU Resident Drawer page describes what it does like
this.

> The GPU Resident Drawer automatically uses the BatchRendererGroup API to draw
> GameObjects with GPU instancing, which reduces the number of draw calls and frees
> CPU processing time.
>
> — Unity Manual 6000.3, *Enable the GPU Resident Drawer in URP*

Whether the list's "GPU instancing" means the material's Enable GPU Instancing path or also
covers the BatchRendererGroup path, **the docs do not distinguish.** Since cross-fading
requires the GPU Resident Drawer, it is natural to read the BatchRendererGroup path as
selecting Mesh LODs. But the docs do not say so. On 6000.3, check it in a real scene.

Static batching is on the list in both versions. With Static Batching on in Player
settings and the object marked Batching Static, that object draws at LOD0.

### Direct draw APIs need the LOD named

Drawing directly with the `Graphics.RenderMesh*` family has no automatic selection either.

> The following APIs do not support automatic Mesh LOD selection and require
> explicitly specifying which LOD to draw. To specify an LOD in these methods, use
> the forceMeshLod property in the RenderParams struct.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

The 6000.3 list has `Graphics.RenderMeshInstanced`, `Graphics.RenderMeshPrimitives` and
`Graphics.RenderMeshIndirect`. The 6000.6 list drops `RenderMeshIndirect`.

### 6000.3 has "no functionality to visualize" the LOD

One more line exists only on the 6000.3 page.

> Unity doesn’t provide functionality to visualize which Mesh LOD index is being
> rendered.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

The 6000.6 page drops that sentence. Instead 6000.6 gained things 6000.3 does not have: a
"Preview LOD levels and transitions" section on the cross-fade page, and an LOD selection
bar (colored boxes per LOD and a camera icon) in the Mesh Renderer reference. The 6000.3
Mesh Renderer page has no such bar.

On 6000.3 the one inspection tool the docs give is the LOD slider in the mesh asset's
Inspector.

> In the Mesh Inspector window, use the LOD slider to select and view one of
> available LODs.
>
> — Unity Manual 6000.3, *Generate LODs on import*

That shows which LODs the asset holds, not which LOD this object is drawing at in Play
mode. So the example below includes a script that forces the LOD instead.

## The LOD is picked by screen size

The runtime rule is one line.

> For meshes that have LODs, Unity selects a LOD index automatically based on the
> size of the object on the screen.
>
> — Unity Manual 6000.3, *Mesh LOD runtime quality*

There is one knob for the whole project and two per object.

| Scope | UI | Script | What it does |
|---|---|---|---|
| Project | Quality > Level of Detail > **Mesh LOD Threshold** | `QualitySettings.meshLodThreshold` (`float`) | higher moves to coarser LODs sooner |
| Object | Mesh Renderer > Mesh LOD > **LOD Selection Bias** | `Renderer.meshLodSelectionBias` (`float`) | added to the computed LOD value |
| Object | Mesh Renderer > Mesh LOD > **LOD Override** / **Override Level** | `Renderer.forceMeshLod` (`short`) | turns automatic selection off and pins the LOD; `-1` is automatic |

> Increasing the Mesh LOD Threshold setting makes Unity favor less detailed LODs in
> the evaluation process.
>
> This setting can have different values for different quality levels.
>
> — Unity Manual 6000.3, *Mesh LOD runtime quality*

> Force a specific Mesh LOD level for this renderer if the mesh has Mesh LODs. If the
> value is -1, Unity uses the default Mesh LOD selection method.
>
> — Unity Scripting API 6000.3, `Renderer.forceMeshLod`

How the bias is added is in the Mesh Renderer reference, with an example.

> Both the calculated index and the LOD Selection Bias value can be a decimal. Unity
> floors the sum of the values to calculate the LOD index. For example: if Unity
> calculated an index value of 4.3, and the bias value is 0.9, the resulting LOD
> index is 5.
>
> — Unity Manual 6000.3, *Mesh Renderer component reference*

The computed value and the bias are added, then floored. So a bias under 1 can still move
the LOD.

**None of the three has a documented default or range.** The pairing of UI name and
script property is my match by identical description text; the docs never say "this UI is
this property".

Whether selection is per camera is not documented either. With several cameras, such as
split screen, check it yourself.

### Do not mix it with LOD Group

> Using Mesh LOD in combination with LOD Group might lead to unexpected outcomes and
> is not recommended.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

Dropping a model with Generate Mesh LODs on into a prefab that already uses LOD Group is
exactly this case. Use one or the other.

## Prerequisites: versions and settings

**Version.** Mesh LOD arrived in Unity 6.2. It is in 6000.3 LTS.

> Introduced Mesh LOD, a Level of Detail (LOD) system that enables efficient
> rendering of LODs embedded within meshes.
>
> — Unity 6000.2.0 Release Notes, Features

**Packages.** The docs name no extra package for Mesh LOD; it runs on import settings and
renderer settings alone. There is no per-render-pipeline support table either; the
cross-fade steps are written for URP only.

| To do | You need | Where |
|---|---|---|
| Generate LODs | Unity 6000.2 or later, a mesh with at least 256 triangles | model Import Settings |
| Smooth LOD switches (cross-fade) | URP, GPU Resident Drawer, LOD Cross Fade | URP Asset, Universal Renderer, Project Settings |
| Generate from code (not on import) | `UnityEditor.MeshLodUtility` | an Editor script |

### Import settings

Select the model (FBX and so on) and turn it on in the Inspector's **Model** tab.

1. Select the model asset.
2. In the **Model** tab's **Mesh LODs** section, tick **Generate Mesh LODs**.
3. Pick the options below if you need them.
4. Click **Apply**.

| Option | What the docs say |
|---|---|
| Generate Mesh LODs | "Generates mesh LODs for the asset and its child assets automatically." |
| Discard Odd Levels | "Reduces the number of generated LODs by discarding all LODs with an odd index (LOD1, LOD3, and so on)." |
| Limit LODs | "Limits the number of LODs that Unity generates." |
| Maximum Levels | "Defines the maximum number of levels to generate." |

> In the Inspector window, in the Mesh LODs section, select Generate mesh LODs.
>
> — Unity Manual 6000.3, *Generate LODs on import*

Turning it off is clearing the same box and clicking Apply. The generated LOD data is
discarded then.

### Turning on cross-fade (URP)

If the shape popping at the moment the LOD changes bothers you, turn on cross-fading. Mesh
LOD has two conditions.

> Mesh LOD supports the LOD cross-fade feature with the following limitations: GPU
> Resident Drawer must be enabled in a project. Mesh LOD does not support custom
> transition zones.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

The steps for the GPU Resident Drawer are on the URP page.

1. In **Project Settings > Graphics**, under Shader Stripping, set **BatchRendererGroup
   Variants** to **Keep All**.
2. In the active URP Asset, check **SRP Batcher** is enabled. If it is hidden, turn on Show
   All Advanced Properties from the ⋮ menu.
3. In the same URP Asset, set **GPU Resident Drawer** to **Instanced Drawing**.
4. Open the Universal Renderer from the Renderer List and set **Rendering Path** to
   **Forward+**.
5. In the URP Asset, enable **LOD Cross Fade**.

> In the Universal Render Pipeline (URP) Asset, enable LOD Cross Fade.
>
> — Unity Manual 6000.3, *Make Mesh LOD transitions smooth*

A project not on Forward+ (Forward, Deferred) changes rendering path at step 4. That
affects lighting and other rendering features too, so whether to switch for cross-fading
alone is a separate call.

## Where and why to use it

Using LOD Group meant making LOD meshes separately in an external tool. With hundreds of
background props, that is real work. Mesh LOD turns it into **one import checkbox**. So
these are the places it fits.

- **Scenes with many static background props.** Rocks, building shells, props — meshes whose
  screen size varies a lot. The triangle savings show up straight away.
- **Prototypes with no artist time for LODs.** Turn it on, then switch it off for the
  meshes that break, or move those to LOD Group.

### An Editor script that enforces the import setting per folder

With many assets you cannot tick the box model by model. An `AssetPostprocessor` turns on
Generate Mesh LODs for models under one folder only. Put the file in an `Editor` folder,
because the `UnityEditor` namespace does not go into a build.

It uses three properties.

> `public bool generateMeshLods { get; set; }` — If true, Unity generates Mesh LOD
> levels for this mesh during import.
>
> `public int maximumMeshLod { get; set; }` — A negative value means that there is no
> limit on the number of LOD levels.
>
> `public MeshLodUtility.LodGenerationFlags meshLodGenerationFlags { get; set; }`
>
> — Unity Scripting API 6000.3, `ModelImporter`

The 6000.3 docs list one value for `LodGenerationFlags`: `DiscardOddLevels`.

```csharp
// Assets/Editor/MeshLodImportRule.cs
using UnityEditor;

// Turns on Mesh LOD generation only for models under the given folder.
public class MeshLodImportRule : AssetPostprocessor
{
    // Only models under this folder are affected
    private const string TargetFolder = "Assets/Art/Props/";

    // Negative means no limit on generated levels (ModelImporter.maximumMeshLod docs)
    private const int NoLevelLimit = -1;

    // Props stop at LOD4
    private const int PropMaxLevel = 4;

    private void OnPreprocessModel()
    {
        if (!assetPath.StartsWith(TargetFolder))
        {
            return;
        }

        var importer = (ModelImporter)assetImporter;
        importer.generateMeshLods = true;
        importer.maximumMeshLod = PropMaxLevel;

        // Discard odd LODs to keep the index buffer growth down
        importer.meshLodGenerationFlags = MeshLodUtility.LodGenerationFlags.DiscardOddLevels;
    }
}
```

Swap `PropMaxLevel` for `NoLevelLimit` and the generator runs until it stops on its own.
Models already imported are not touched; right-click the folder and **Reimport**.

### A component that pins the LOD during play

6000.3 has no way to show which LOD is being drawn (quoted above). So do the reverse:
**pin the LOD** and look at the screen. `Renderer.forceMeshLod` is a `short` and `-1` means
automatic selection. How many LODs a mesh has comes from `Mesh.lodCount` (`int`).

```csharp
using UnityEngine;

// Pins every child renderer to the given Mesh LOD. -1 returns them to automatic selection.
public class MeshLodPreview : MonoBehaviour
{
    // Renderer.forceMeshLod docs: -1 uses the default selection method
    private const short AutomaticSelection = -1;

    // Slider ceiling; the applied value is clamped to lodCount - 1 per mesh
    private const int SliderMaxLevel = 8;

    [Header("Preview")]
    [Tooltip("-1 is automatic. 0 or more pins that LOD.")]
    [Range(AutomaticSelection, SliderMaxLevel)]
    [SerializeField] private int _forcedLevel = AutomaticSelection;

    [Tooltip("Added to the computed LOD value. Positive moves toward coarser LODs.")]
    [SerializeField] private float _selectionBias;

    private void OnEnable()
    {
        Apply();
    }

    private void OnDisable()
    {
        // Disabling the component hands selection back to Unity
        foreach (var target in GetComponentsInChildren<Renderer>())
        {
            target.forceMeshLod = AutomaticSelection;
            target.meshLodSelectionBias = 0f;
        }
    }

    private void OnValidate()
    {
        if (isActiveAndEnabled)
        {
            Apply();
        }
    }

    private void Apply()
    {
        foreach (var target in GetComponentsInChildren<Renderer>())
        {
            Mesh mesh = FindMesh(target);
            if (mesh == null)
            {
                continue;
            }

            target.meshLodSelectionBias = _selectionBias;
            target.forceMeshLod = ClampLevel(_forcedLevel, mesh.lodCount);
        }
    }

    private static short ClampLevel(int requested, int lodCount)
    {
        if (requested < 0 || lodCount <= 0)
        {
            return AutomaticSelection;
        }

        return (short)Mathf.Min(requested, lodCount - 1);
    }

    private static Mesh FindMesh(Renderer target)
    {
        if (target is SkinnedMeshRenderer skinned)
        {
            return skinned.sharedMesh;
        }

        if (target.TryGetComponent(out MeshFilter filter))
        {
            return filter.sharedMesh;
        }

        return null;
    }
}
```

The `mesh == null` check is not shortened to `?.`. `Mesh` and `Renderer` are
`UnityEngine.Object`s, and a destroyed one can linger as a C# reference that is not
`null`. `?.` misses that; `==` catches it, because Unity overrides it.

### Order of setup in a scene

1. Tick Generate Mesh LODs in the model's Import Settings and Apply (or use the Editor
   script above).
2. Select the mesh asset in the Project window and use the Inspector's LOD slider to confirm
   LODs were made. Under 256 triangles, there are none here.
3. Add `MeshLodPreview` to the object you want to check (or its parent).
4. In Play mode or the Scene view, raise `Forced Level` through 0, 1, 2 … and see where the
   shape breaks.
5. For a mesh that breaks, cut it off before that level with Limit LODs/Maximum Levels, or
   give the object a negative LOD Selection Bias to push it toward finer LODs.
6. Set the overall tendency with the Quality setting Mesh LOD Threshold. It can differ per
   quality level.
7. When done, remove or disable `MeshLodPreview`. Disabling returns automatic selection.

### Mesh LOD or LOD Group

| Situation | Pick | Why |
|---|---|---|
| No time to author LOD meshes | Mesh LOD | generated on import |
| You want a cheaper material at distance | LOD Group | Mesh LOD has no per-LOD material |
| You want to cut a skinned character's skinning cost | LOD Group | Mesh LOD deforms LOD0 |
| You want per-LOD transition widths | LOD Group | Mesh LOD has no custom transition zones |
| On 6000.3, drawing via GPU instancing or Entities Graphics | check in the scene first | on 6000.3's LOD0-only list |
| You want to save memory | neither | Mesh LOD grows the index buffer too |

### Where not to use it

- **Prefabs that already have LOD Group.** The docs say not to mix them.
- **Characters where skinning is the bottleneck.** Triangles drop, the deformation work does
  not.
- **Backgrounds combined by static batching.** Both versions pin them to LOD0. Pick one of
  the two.
- **Highly curved meshes or meshes in many pieces.** The generator page warns about them
  directly.

> The generator might produce undesired results on meshes with a high curvature or
> meshes that consist of many disconnected pieces.
>
> — Unity Manual 6000.3, *Mesh LOD generator*

- **Saving memory on a memory-tight platform.** Mesh LOD reduces what is drawn, not what is
  stored.

## Summary

- Mesh LOD stacks the LODs **into the original mesh's index buffer**. The vertex buffer is
  shared; the index buffer grows by up to 100%.
- So per-vertex cost (skinning), materials and renderer settings stay **at LOD0**.
- Meshes under 256 triangles get no LODs.
- Selection is by screen size. The knobs are Mesh LOD Threshold (project) and LOD Selection
  Bias and LOD Override (object). Defaults and ranges are undocumented.
- **The 6000.3 docs also put GPU instancing and Entities Graphics on the LOD0-only list.**
  The 6000.6 page drops them, with no reason given.
- 6000.3 cannot show the LOD being drawn in play. Pinning it with `Renderer.forceMeshLod`
  is the quickest check.
- Do not mix it with LOD Group. Cross-fading on URP needs the GPU Resident Drawer.

---

### References

- [Introduction to Mesh LOD (6000.6, ko-kr) — Unity Manual](https://docs.unity.com/ko-kr/engine/6000.6/manual/analysis/graphics-performance-profiling/lod/mesh-lod/mesh-lod-introduction)
- [Introduction to Mesh LOD (6000.6) — Unity Manual](https://docs.unity.com/en-us/engine/6000.6/manual/analysis/graphics-performance-profiling/lod/mesh-lod/mesh-lod-introduction)
- [Introduction to Mesh LOD (6000.3) — Unity Manual](https://docs.unity.com/en-us/engine/6000.3/manual/analysis/graphics-performance-profiling/lod/mesh-lod/mesh-lod-introduction)
- [Mesh LOD generator (6000.3) — Unity Manual](https://docs.unity.com/en-us/engine/6000.3/manual/analysis/graphics-performance-profiling/lod/mesh-lod/mesh-lod-generator)
- [Generate LODs on import (6000.3) — Unity Manual](https://docs.unity.com/en-us/engine/6000.3/manual/analysis/graphics-performance-profiling/lod/mesh-lod/mesh-lod-generate-lods)
- [Mesh LOD runtime quality (6000.3) — Unity Manual](https://docs.unity.com/en-us/engine/6000.3/manual/analysis/graphics-performance-profiling/lod/mesh-lod/mesh-lod-quality)
- [Make Mesh LOD transitions smooth (6000.3) — Unity Manual](https://docs.unity.com/en-us/engine/6000.3/manual/analysis/graphics-performance-profiling/lod/mesh-lod/lod-transitions-mesh-lod)
- [Troubleshooting Mesh LOD (6000.3) — Unity Manual](https://docs.unity.com/en-us/engine/6000.3/manual/analysis/graphics-performance-profiling/lod/mesh-lod/mesh-lod-troubleshooting)
- [Level of detail (LOD) (6000.3) — Unity Manual](https://docs.unity.com/en-us/engine/6000.3/manual/analysis/graphics-performance-profiling/lod/level-of-detail)
- [Configure LOD Group (6000.3) — Unity Manual](https://docs.unity.com/en-us/engine/6000.3/manual/analysis/graphics-performance-profiling/lod/lod-group/lod-group-configure)
- [Model tab Import Settings (6000.3) — Unity Manual](https://docs.unity.com/en-us/engine/6000.3/manual/assets-and-media/asset-types/models/importing/fbximporter-model)
- [Mesh Renderer component reference (6000.3) — Unity Manual](https://docs.unity.com/en-us/engine/6000.3/manual/assets-and-media/asset-types/mesh/components-reference/class-mesh-renderer)
- [Mesh Renderer component reference (6000.6) — Unity Manual](https://docs.unity.com/en-us/engine/6000.6/manual/assets-and-media/asset-types/mesh/components-reference/class-mesh-renderer)
- [Enable the GPU Resident Drawer in URP (6000.3) — Unity Manual](https://docs.unity.com/en-us/engine/6000.3/manual/analysis/graphics-performance-profiling/in-urp/reduce-draw-calls-urp/reduce-rendering-work-on-cpu/gpu-resident-drawer)
- [Renderer.forceMeshLod (6000.3) — Unity Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/renderer/forcemeshlod)
- [Renderer.meshLodSelectionBias (6000.3) — Unity Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/renderer/meshlodselectionbias)
- [Mesh.lodCount (6000.3) — Unity Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/mesh/lodcount)
- [QualitySettings.meshLodThreshold (6000.3) — Unity Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/qualitysettings/meshlodthreshold)
- [ModelImporter.generateMeshLods (6000.3) — Unity Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityeditor/modelimporter/generatemeshlods)
- [ModelImporter.maximumMeshLod (6000.3) — Unity Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityeditor/modelimporter/maximummeshlod)
- [ModelImporter.meshLodGenerationFlags (6000.3) — Unity Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityeditor/modelimporter/meshlodgenerationflags)
- [MeshLodUtility.LodGenerationFlags (6000.3) — Unity Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityeditor/meshlodutility/lodgenerationflags)
- [Unity 6000.2.0 Release Notes — Unity](https://unity.com/releases/editor/whats-new/6000.2.0)

This post started when a related search, while I was reading up on ordinary LOD, led me to
the *Introduction to Mesh LOD* page of the Unity 6000.6 manual (a ko-kr URL with an English
body). The quotes in the post come from the 6000.3 and 6000.6 copies, fetched and compared
on the same day.
