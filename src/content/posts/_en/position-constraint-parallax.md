---
pubDatetime: 2026-12-02T12:00:00+09:00
title: "Position Constraint Parallax Has No Documented Evaluation Time"
lang: en
translationKey: position-constraint-parallax
featured: false
draft: false
tags:
  - Unity
  - 2D
  - Camera
  - Cinemachine
  - C#
description: "A post built a 2D parallax background with no code, using only Position Constraint's Weight, and I checked it against the Unity 6000.3 docs. That Weight works as the parallax factor is explained by the docs. Where in the frame a Constraint is evaluated is not, and that gap matters once Cinemachine moves the camera in LateUpdate."
---

While looking for a way to lay out a 2D side-scrolling background, I came across
a [post on parallax scrolling](https://gdmc-total.tistory.com/38) on GDMC's dev
journal. It stood out because it uses no code at all. The background is split
into layers — sky, mountains, trees, grass — each layer gets a **Position
Constraint** component with the camera as its source, and only the `Weight`
differs. As the post puts it, 1 makes a layer stick to the source exactly, about
0.9 makes it move slowly like a distant layer, and something near 0.1 makes it
move quickly like a close one.

That this works at all is explained by the Unity docs. So instead of repeating
it, this post follows **three things the original did not cover** through the
Unity 6000.3 LTS documentation: why Weight reads directly as a parallax factor,
what happens vertically, and **when** in the frame a Constraint is computed. The
docs have no answer for the last one.

The baseline is **Unity 6000.3**, with **Cinemachine 3.1.8**, the version
released for 6000.3. The packages and sprite settings you need are collected
under "What You Need" further down, and "Where and Why to Use It" walks through
applying both approaches (Position Constraint and a script) in a real scene. To
get straight to work, start there.

## Table of contents

## Weight Is the Parallax Factor

The Position Constraint manual defines the two ends of Weight like this.

> A weight of 1 causes the Constraint to move this GameObject at the same rate
> as its source GameObjects.
>
> A weight of 0 removes the effect of the Constraint completely.

— Unity 6000.3 Manual, Position Constraint component

With the camera as the source, those two lines are the two ends of parallax.

- **Weight 1** — the layer moves at the same rate as the camera. On screen it
  **stands still.** That is how an infinitely distant sky or moon looks.
- **Weight 0** — the same as having no Constraint. The layer is fixed in the
  world and, on screen, **slides past by the full camera movement.** It sits at
  the same depth as the ground the character stands on.

In between, the on-screen speed comes out at roughly `(1 − Weight) × camera
movement`. So the original's "0.9 is far, 0.1 is near" points the right way.
But **the docs do not give the formula for how intermediate values blend the
position.** What they guarantee is the two ends, and that Weight applies to every
source.

> This weight affects all source GameObjects.

One spot in the original is confusing. The setup step uses "the camera that
shows the screen" as the source, but the Weight explanation says 1 makes the
layer "stick to the character". In a game where the camera follows the
character the results look similar, but the factor is measured against **the
object set as the source**. If the source is the character, the background jumps
whenever the character jumps. Parallax is about the viewpoint moving, so the
source has to be the camera.

### Why Activate Keeps the Offset

The Weight 1 sky does not teleport onto the camera because of `Activate`.

> Activate saves the current offset from the source GameObjects in Position At
> Rest and Position Offset, then enables Is Active and Lock.

Place the background where you want it in the Editor and press Activate, and the
current difference is stored as `Position Offset`. `Zero`, by contrast, clears
that offset and snaps the object onto the source.

> Sets the position of the constrained GameObject to the source GameObjects.

There is no reason to touch `Lock` during play. The docs say as much.

> This property has no effect in Play mode.

## Cut the Vertical Axis With Freeze Position Axes

The original only deals with horizontal movement. But a Position Constraint
controls X, Y and Z by default. When the camera follows a jumping character up
and down, the background gets dragged up and down with the same Weight. If that
is unwanted, cut the axis.

> Enable X, Y, or Z to allow the Constraint to control the corresponding axes.

— Freeze Position Axes

Only the axes **checked** are moved by the Constraint. Because the name says
"Freeze" it is easy to read the other way round: a checked axis is not frozen,
**a checked axis is controlled.** An unchecked axis falls back to this value.

> The X, Y, and Z values to use when Weight is 0 or when the corresponding
> Freeze Position Axes is not enabled.

— Position At Rest

That leaves three options.

| What you want | Freeze Position Axes | Result |
| --- | --- | --- |
| Horizontal parallax only | X only | Y held at `Position At Rest`; the horizon stays put |
| Vertical at the same factor | X and Y | the background follows jumps at the same ratio |
| Vertical at a different factor | impossible | there is only one Weight, so axes can't differ |

The last row is the limit of the Constraint approach. **There is one Weight per
component**, so a combination such as following horizontally at 0.8 while
staying screen-locked vertically cannot be built.

## When Is a Constraint Computed? The Docs Don't Say

This is the core point the original never touched.

Putting camera-follow code in `LateUpdate` is long-standing advice in the Unity
docs.

> LateUpdate is called after all Update functions have been called. This is
> useful to order script execution. For example a follow camera should always
> be implemented in LateUpdate because it tracks objects that might have moved
> inside Update.

— Unity 6000.3 Scripting API, MonoBehaviour.LateUpdate

Cinemachine also moves the camera around that point by default.
`CinemachineBrain`'s `Update Method` has four options, and Smart Update is the
recommended one.

| Update Method | Official description |
| --- | --- |
| Fixed Update | "Synchronize CinemachineCamera update with the Physics module, in FixedUpdate." |
| Late Update | "In MonoBehaviour LateUpdate." |
| Smart Update | "Update each CinemachineCamera according to how its target is updated. This is the recommended setting." |
| Manual Update | "CinemachineCameras do not update automatically." |

So the question is this. **After the camera moves in LateUpdate, does the
Position Constraint read that new position within the same frame?** If it does,
the background lines up with the camera exactly. If not, the background follows
a camera position one frame old.

This is all the Constraints overview page says about timing.

> When updating the GameObject, Unity evaluates Constraint components from
> first to last as they appear in the Inspector window.

The order **among Constraints** on one object is documented. Where that sits
**in the frame** relative to `Update`, `LateUpdate` and animation is not. The
6000.3 manual page on event function execution order does not mention
Constraints in its text either.

So this part **cannot be guaranteed from the docs.** What can be stated is this.

- In a setup where LateUpdate or Cinemachine moves the camera, there is **no
  documented basis** that a Position Constraint background uses the same
  frame's camera position.
- There is no documented basis that it lags by a frame, either. You have to run
  it and watch whether the background's edges shake.
- If they shake, the docs offer no Constraint setting to fix it. The way out is
  **a script that owns the timing of the calculation**, which is what the
  example below does.

### When the Camera Follows a Physics Object

Sometimes the shake comes from the camera rather than the background. If the
character moves with a `Rigidbody2D`, its position changes on the `FixedUpdate`
cycle.

> Unlike MonoBehaviour.Update(), which is called once per rendered frame,
> FixedUpdate may be called zero, one, or multiple times per frame depending on
> the frame rate and simulation needs.

— Unity 6000.3 Scripting API, MonoBehaviour.FixedUpdate

When rendered frames come more often than physics steps, the character stays
still on some frames and moves in a lump on others. The description of
`Rigidbody2D.interpolation` is exactly this symptom.

> It can be useful to switch this on when the graphics update is much more
> frequent than the physics update because the object can appear to move along
> in jerky "hops" rather than having smooth motion.

— Unity 6000.3 Scripting API, Rigidbody2D.interpolation

| RigidbodyInterpolation2D | Official description |
| --- | --- |
| None | "Do not apply any smoothing to the object's movement." |
| Interpolate | "Smooth movement based on the object's positions in previous frames." |
| Extrapolate | "Smooth an object's movement based on an estimate of its position in the next frame." |

If the character moves in hops, the camera follows in hops, and a parallax
background shows that amplified by its factor. When the background shakes, turn
on **the character's interpolation first**. The API description of
`CinemachineBrain.UpdateMethod` points the same way.

> Depending on how the target GameObjects are animated, adjust the update
> method to minimize the potential jitter.

## A Constraint Can't Loop the Background

The original does not deal with the point where the background ends. A Position
Constraint only makes a position follow at a ratio; it has **no way to snap a
layer back** every fixed distance. If the map is longer than the background
image, the edge eventually shows.

Snapping back needs the layer's width. `Renderer.bounds` gives the world-space
width.

> The bounding box of the renderer in world space.
>
> This is the axis-aligned bounding box fully enclosing the object in world
> space.

— Unity 6000.3 Scripting API, Renderer.bounds

Put one more copy of the same image on each side, and when the distance between
the camera and the layer's center exceeds one image width, move the layer by one
width. With an image drawn to join seamlessly left to right, the jump is
invisible.

Another option repeats one image across a wide area: set
`SpriteRenderer.drawMode` to `Tiled`.

> the corners will remain unscaled while the other sections will be repeated
> instead of stretched.

— Unity 6000.3 Scripting API, SpriteDrawMode.Tiled

The drawn area is then set with `SpriteRenderer.size`, a value used only in the
Sliced and Tiled modes. Tiled is 9-slice based, so it uses `Sprite.border` to
decide which parts repeat. The Sprite Renderer manual sets the same condition.

> Repeats the sprite texture to fill the new dimensions of the sprite. Use this
> option only if you 9-slice the sprite.

— Unity 6000.3 Manual, Sprite Renderer component reference (Draw Mode: Tiled)

Check the border in the Sprite Editor before using it on a background sprite
with no border set.

## What You Need: Packages and Sprite Settings

On Unity 6000.3, this is all either approach needs.

| What | When you need it | How to tell it's installed |
| --- | --- | --- |
| 2D Sprite package | any time you use sprites | the texture Import Settings show an **Open Sprite Editor** button if installed, an **Install 2D Sprite Package** button if not |
| Cinemachine 3.1.8 (`com.unity.cinemachine`) | the Cinemachine version of approach B, or whenever Cinemachine moves the camera | install from the Package Manager; the release for 6000.3 is 3.1.8 |
| Position Constraint | approach A | nothing to install; the manual's only step is to find it under Add Component, with no package mentioned |

The sprite docs put the 2D Sprite package up front as a prerequisite.

> To use sprites, make sure the 2D Sprite package is installed in your project.

— Unity 6000.3 Manual, Sprites

A project made from the 2D template usually has it already, but if you started
from a 3D or URP template, checking for the buttons in the table is the quickest
way.

On 6000.3, Cinemachine is still a package you install through the Package
Manager. The package list page pins the version.

> Package version 3.1.8 is released for Unity Editor version 6000.3.

The Cinemachine 3.1 manual notes that installation changes in later versions.
That does not apply to work on 6000.3, but it is why the package disappears from
the Package Manager once you upgrade.

> In Unity 6.6 and later, Cinemachine is a core package that's distributed with
> your Unity Editor, so Cinemachine 3 isn't available in the Package Manager.

### Importing Background Sprites and Draw Order

Set three things when importing the layer images.

- **Texture Type: Sprite (2D and UI).** A 2D project sets this automatically.

  > In a 2D project, Unity automatically sets Texture Type to Sprite (2D and
  > UI) when you import an image.

- **Pixels Per Unit.** How many pixels fit in one world unit. If it differs
  between layers, art drawn at the same resolution lands at different sizes, so
  keeping the layer images on the same value is easiest.

  > The number of pixels of width/height in the Sprite image that correspond to
  > one distance unit in world space.

- **Border, for an image repeated with Tiled.** Set L, R, T and B in the Sprite
  Editor. For an image repeated whole, like a sky, leave the border at 0.

Which layer draws in front is decided by the Sprite Renderer's sorting values,
not by Z position.

| Property | Official description |
| --- | --- |
| Sorting Layer | "Sets which layer the sprite belongs to, which determines when Unity renders it." |
| Order in Layer | "Sets which sublayer the sprite belongs to within its Sorting Layer. Unity renders lower values before higher values." |

Within one Sorting Layer, give **farther layers a lower Order in Layer**. Leaving
gaps — sky 0, distant mountains 10, trees 20, grass 30 — makes it easy to slot
a layer in later.

## Where and Why to Use It

### Approach A: Lay It Out With Position Constraint

This one is done entirely in the Inspector, with no code. Here is the original
post's method broken into steps.

1. **Create the layer objects.** One object with a Sprite Renderer per layer,
   with Order in Layer set as above.
2. **Add a Position Constraint.** Select the layer and search for it under Add
   Component.

   > click Add Component search for the type of Constraint you want to add, and
   > click it to add it.

3. **Make the camera the source.** Drag the Main Camera from the Hierarchy into
   the Sources list. In a Cinemachine scene, use **the Unity Camera that has the
   Brain**, not the Cinemachine Camera; that is the camera actually drawing the
   screen.

   > drag that GameObject from the Hierarchy (or from the Scene view) into the
   > Sources list.

4. **Choose the Weights.** Start around sky `1`, distant mountains `0.9`, trees
   `0.6`, grass `0.3`, then tune by eye in Play mode. The numbers are only a
   starting point, not values the docs prescribe.
5. **Check only X in Freeze Position Axes.** Check Y too if the layer should
   follow vertically.
6. **Put the background in place and press Activate.** A freshly added
   Constraint is off.

   > When you add a Constraint component to a GameObject, the Constraint is
   > inactive and unlocked by default.

   Activate stores the current difference from the camera in Position Offset and
   turns on Is Active and Lock. Pressing `Zero` instead snaps the background
   onto the camera, so watch out.

7. **Move the camera in Play mode.** If the background's edges look shaky, move
   to approach B.

### A Parallax Layer Moved Into a Script

This uses a factor with **the same meaning** as Position Constraint's Weight,
but fills the three gaps: a factor per axis, endless looping, and **the timing of
the calculation**.

Set up the camera side first. Cinemachine 3.1 has a preset camera for 2D: create
it with `GameObject > Cinemachine > Targeted Cameras > 2D Camera` and it comes
with a Position Composer suited to 2D. Creating the first Cinemachine Camera also
adds the Brain automatically.

> Unity automatically adds a Cinemachine Brain to the Unity Camera

— Cinemachine 3.1 Manual, Set up a basic Cinemachine environment

Put the player in the new camera's Tracking Target and the camera side is done.

For timing, when Cinemachine is present the work hooks onto
`CinemachineCore.CameraUpdatedEvent`. The API docs describe it like this.

> This event will fire after a brain updates its Camera

— Cinemachine 3.1 API, CinemachineCore.CameraUpdatedEvent

Its type is `CinemachineCore.BrainEvent`, which is a
`UnityEvent<CinemachineBrain>`, so the handler receives which brain was updated.

The script below has `using Unity.Cinemachine;`, so **it does not compile
without the Cinemachine package.** A version for projects without Cinemachine
follows it. Save it as `ParallaxLayer.cs`, matching the class name.

```csharp
using Unity.Cinemachine;
using UnityEngine;

/// <summary>
/// Moves a background layer by the camera's movement times a factor.
/// The factor means the same as Position Constraint's Weight:
/// 1 = moves with the camera and stays fixed on screen (farthest layer),
/// 0 = fixed in the world (same depth as the foreground).
/// Requires the Cinemachine 3.1 package.
/// </summary>
[DefaultExecutionOrder(ParallaxLayer.RunAfterCameraScripts)]
[RequireComponent(typeof(SpriteRenderer))]
public class ParallaxLayer : MonoBehaviour
{
    // Pushes the LateUpdate path (camera without a brain) after default-order scripts.
    public const int RunAfterCameraScripts = 100;

    private const float ScreenLocked = 1f;
    private const float WorldLocked = 0f;

    [Header("Parallax")]
    [Tooltip("Horizontal factor. 1 = fixed on screen, 0 = fixed in the world")]
    [Range(WorldLocked, ScreenLocked)]
    [SerializeField] private float _factorX = 0.5f;

    [Tooltip("Vertical factor. Leave at 1 if the horizon shouldn't bob when jumping")]
    [Range(WorldLocked, ScreenLocked)]
    [SerializeField] private float _factorY = ScreenLocked;

    [Header("Loop")]
    [Tooltip("Repeat endlessly left and right. Needs a seamless image and child copies on both sides")]
    [SerializeField] private bool _loopX = true;

    [Header("Camera")]
    [Tooltip("Uses Camera.main when left empty")]
    [SerializeField] private Camera _targetCamera;

    private Transform _cameraTransform;
    private Vector3 _lastCameraPosition;
    private float _tileWidth;
    private bool _isDrivenByCinemachine;

    private void Awake()
    {
        if (_targetCamera == null)
        {
            _targetCamera = Camera.main;
        }

        _cameraTransform = _targetCamera.transform;

        // World width of the center image. Place the side children this far apart.
        if (TryGetComponent(out SpriteRenderer spriteRenderer))
        {
            _tileWidth = spriteRenderer.bounds.size.x;
        }

        _isDrivenByCinemachine = _targetCamera.TryGetComponent(out CinemachineBrain _);
    }

    private void OnEnable()
    {
        _lastCameraPosition = _cameraTransform.position;

        if (_isDrivenByCinemachine)
        {
            CinemachineCore.CameraUpdatedEvent.AddListener(OnCameraUpdated);
        }
    }

    private void OnDisable()
    {
        if (_isDrivenByCinemachine)
        {
            CinemachineCore.CameraUpdatedEvent.RemoveListener(OnCameraUpdated);
        }
    }

    // Used only when the camera has no brain. Must run after the script that moves the camera.
    private void LateUpdate()
    {
        if (!_isDrivenByCinemachine)
        {
            FollowCamera();
        }
    }

    // Called right after a brain moves its camera. With several brains, only react to ours.
    private void OnCameraUpdated(CinemachineBrain brain)
    {
        if (brain.OutputCamera == _targetCamera)
        {
            FollowCamera();
        }
    }

    private void FollowCamera()
    {
        Vector3 cameraPosition = _cameraTransform.position;
        Vector3 delta = cameraPosition - _lastCameraPosition;
        _lastCameraPosition = cameraPosition;

        transform.position += new Vector3(delta.x * _factorX, delta.y * _factorY, 0f);

        if (_loopX && _tileWidth > 0f)
        {
            WrapHorizontally(cameraPosition.x);
        }
    }

    // Once the camera is a full width away, move the layer one width toward it.
    private void WrapHorizontally(float cameraX)
    {
        float distance = cameraX - transform.position.x;

        if (Mathf.Abs(distance) >= _tileWidth)
        {
            float step = Mathf.Sign(distance) * _tileWidth;
            transform.position += new Vector3(step, 0f, 0f);
        }
    }
}
```

A few points.

- **It works in deltas.** Instead of assigning the camera position times a
  factor, it adds only the movement since last time. Where you placed the layer
  in the Editor stays the starting point, which plays the role of Position
  Constraint's Activate.
- **The docs don't say how many times per frame `CameraUpdatedEvent` fires.**
  With the brain on Fixed Update the camera updates in `FixedUpdate`, and
  `FixedUpdate` runs anywhere from zero to several times per frame. So the code
  does not rely on a count: with deltas, the accumulated movement is the same
  however often it is called.
- `_targetCamera` and `brain.OutputCamera` are `UnityEngine.Object`s, so they
  are compared with `== null` and `==` rather than `?.` or `??`. A destroyed
  Unity object still leaves a C# reference behind, and `?.` does not treat that
  state as null. On a plain C# object, `?.` is fine.
- The looping children use the same image as the center sprite, placed at
  `±_tileWidth`. `Renderer.bounds` is the bounds of one renderer, so the
  children do not leak into the width calculation.

### A Version Without Cinemachine

If your own script moves the camera, use this version with the Cinemachine
references stripped out. Save it as `SimpleParallaxLayer.cs`.

```csharp
using UnityEngine;

/// <summary>
/// A parallax layer without Cinemachine. The factors mean the same as in ParallaxLayer.
/// Its execution order is pushed back so it runs after a script that moves the camera in LateUpdate.
/// </summary>
[DefaultExecutionOrder(SimpleParallaxLayer.RunAfterCameraScripts)]
[RequireComponent(typeof(SpriteRenderer))]
public class SimpleParallaxLayer : MonoBehaviour
{
    public const int RunAfterCameraScripts = 100;

    private const float ScreenLocked = 1f;
    private const float WorldLocked = 0f;

    [Header("Parallax")]
    [Tooltip("Horizontal factor. 1 = fixed on screen, 0 = fixed in the world")]
    [Range(WorldLocked, ScreenLocked)]
    [SerializeField] private float _factorX = 0.5f;

    [Tooltip("Vertical factor. Leave at 1 if the horizon shouldn't bob when jumping")]
    [Range(WorldLocked, ScreenLocked)]
    [SerializeField] private float _factorY = ScreenLocked;

    [Header("Loop")]
    [Tooltip("Repeat endlessly left and right")]
    [SerializeField] private bool _loopX = true;

    [Header("Camera")]
    [Tooltip("Uses Camera.main when left empty")]
    [SerializeField] private Transform _cameraTransform;

    private Vector3 _lastCameraPosition;
    private float _tileWidth;

    private void Awake()
    {
        if (_cameraTransform == null)
        {
            _cameraTransform = Camera.main.transform;
        }

        if (TryGetComponent(out SpriteRenderer spriteRenderer))
        {
            _tileWidth = spriteRenderer.bounds.size.x;
        }
    }

    private void OnEnable()
    {
        _lastCameraPosition = _cameraTransform.position;
    }

    private void LateUpdate()
    {
        Vector3 cameraPosition = _cameraTransform.position;
        Vector3 delta = cameraPosition - _lastCameraPosition;
        _lastCameraPosition = cameraPosition;

        transform.position += new Vector3(delta.x * _factorX, delta.y * _factorY, 0f);

        if (_loopX && _tileWidth > 0f)
        {
            float distance = cameraPosition.x - transform.position.x;

            if (Mathf.Abs(distance) >= _tileWidth)
            {
                transform.position += new Vector3(Mathf.Sign(distance) * _tileWidth, 0f, 0f);
            }
        }
    }
}
```

`[DefaultExecutionOrder]` is there because even within `LateUpdate`, the order
between scripts is not fixed.

> When multiple scripts have either the same configured execution order or the
> default execution order, the order of execution between them is not
> deterministic.

— Unity 6000.3 Scripting API, DefaultExecutionOrder

Higher values run later. Scripts with no assigned order run in the default slot
between negatives and positives, so `100` puts this after a camera script running
in the default order.

> Scripts are executed in order from lowest first to highest last, for example:
> -200, -100, -50, 50, 100, 200.

If your camera script already has a positive order, raise this value above it.
The same setting is available under `Edit > Project Settings > Script Execution
Order`; the docs say that when the two disagree, the Project Settings value wins.

### Putting It in the Scene

Both scripts go on the same way.

1. **Build the layer structure.** One parent object per layer (Sprite Renderer +
   script), and for a looping layer, two children using the same sprite on the
   left and right. With the parent's Scale at `1`, the children's Local Position
   X is simply `±the sprite's world width`. Give the children the same Order in
   Layer as the parent.

   ```
   Background
   ├─ Sky        (SpriteRenderer, ParallaxLayer: X 1.0, Y 1.0, Loop off)
   ├─ Mountains  (SpriteRenderer, ParallaxLayer: X 0.9, Y 1.0)
   │  ├─ Left    (SpriteRenderer, Local X = -width)
   │  └─ Right   (SpriteRenderer, Local X = +width)
   ├─ Trees      (ParallaxLayer: X 0.6) + Left/Right
   └─ Grass      (ParallaxLayer: X 0.3) + Left/Right
   ```

2. **Add the script and enter the factors.** Start from the same values as
   approach A's Weights. Leaving the camera field empty uses `Camera.main`, so
   the camera drawing the screen needs the `MainCamera` tag.
3. **Remove any Position Constraint left on the layer.** If both write the
   position, which one wins is undefined.
4. **If the player moves with a Rigidbody 2D, turn on Interpolate.** The
   Inspector entry is described like this.

   > Define how the GameObject's movement is interpolated between physics
   > updates. Tip: This is useful when motion tends to be jerky.

5. **Check it in Play mode.** Use the table below to match symptoms.

| Symptom | What to check |
| --- | --- |
| The background doesn't move at all | whether every factor is `1`, or the camera field points at the wrong object |
| The background slides off and its end shows | whether the loop children are on both sides and `_loopX` is on |
| A gap or overlap shows at the loop seam | whether the children's Local X exactly equals the width, and the parent's Scale is `1` |
| The edges shake | player Interpolate, the brain's Update Method, execution order |
| The horizon bobs when jumping | set the vertical factor to `1` |

### Choosing Between Position Constraint and a Script

| Situation | Choose | Why |
| --- | --- | --- |
| A short map a few screens wide, horizontal only | Position Constraint | no code; just tune Weight in the Inspector |
| The background's edges look shaky | Script | the Constraint's evaluation time is undocumented, so there's no knob for it |
| Horizontal and vertical factors must differ | Script | a Constraint has one Weight |
| The map is longer than the background | Script | a Constraint has no way to snap back |

Laying it out quickly with Position Constraint first, then moving to the script
once shaking shows up or the map grows, takes the least work.

### Where Not to Use It

- **Scenes where the camera rotates or zooms.** The calculation above only looks
  at the camera's translation. When the orthographic size changes, the
  background's size on screen changes with it, and this factor does not
  correct for that.
- **A 3D camera sorting by Z depth.** With a perspective camera, simply placing
  layers far away already produces parallax. Stacking this script on top applies
  parallax twice.
- **Both a Constraint and the script on the same layer.** Both write the
  position, so which one wins depends on evaluation order — exactly the part
  the docs leave out.

## Summary

- Position Constraint's Weight reads directly as a parallax factor. **1 is the
  farthest layer, fixed on screen; 0 is the foreground, fixed in the world.**
  The docs guarantee those two ends; they do not give the formula for blending
  intermediate values.
- The source has to be **the camera**, not the character.
- Cut the vertical axis with **Freeze Position Axes**. Despite the name, checked
  axes are the controlled ones. There is one Weight, so axes cannot get
  different factors.
- **The 6000.3 docs do not say where in the frame a Constraint is evaluated.**
  All they give is the order among Constraints on one object. With Cinemachine
  moving the camera around LateUpdate, same-frame synchronization is not
  guaranteed.
- If the background shakes, check the character `Rigidbody2D`'s interpolation
  first; if it persists, move to a script that computes in
  `CinemachineCore.CameraUpdatedEvent`.
- A Constraint cannot loop. Snap back by the `Renderer.bounds` width, or draw
  wide with `SpriteDrawMode.Tiled`.
- What you need is the **2D Sprite package**, plus **Cinemachine 3.1.8** when
  the script works with Cinemachine. Position Constraint needs nothing
  installed.
- Layer order comes from **Sorting Layer and Order in Layer**, not Z. Farther
  layers go lower.
- When computing in `LateUpdate` without Cinemachine, use
  `[DefaultExecutionOrder]` so it runs after the camera script. Scripts sharing
  an order run in no fixed order.

---

### References

- [Position Constraint component — Unity 6000.3 Manual](https://docs.unity.com/en-us/engine/6000.3/manual/working-with-gameobjects/unity-components/constraint-components/class-position-constraint)
- [Constraints — Unity 6000.3 Manual](https://docs.unity.com/en-us/engine/6000.3/manual/working-with-gameobjects/unity-components/constraint-components/constraints)
- [PositionConstraint — Unity 6000.3 Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/animations/positionconstraint)
- [MonoBehaviour.LateUpdate — Unity 6000.3 Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/monobehaviour/lateupdate)
- [MonoBehaviour.FixedUpdate — Unity 6000.3 Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/monobehaviour/fixedupdate)
- [Rigidbody2D.interpolation — Unity 6000.3 Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/rigidbody2d/interpolation)
- [RigidbodyInterpolation2D — Unity 6000.3 Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/rigidbodyinterpolation2d)
- [Renderer.bounds — Unity 6000.3 Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/renderer/bounds)
- [SpriteDrawMode.Tiled — Unity 6000.3 Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/spritedrawmode/tiled)
- [CinemachineCore — Cinemachine 3.1](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/api/Unity.Cinemachine.CinemachineCore.html)
- [CinemachineBrain — Cinemachine 3.1](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineBrain.html)
- [Cinemachine 3.1.8 for Unity 6000.3 — Unity Packages](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/packages-all/pack-safe/com-unity-cinemachine)
- [Set up a basic Cinemachine environment — Cinemachine 3.1](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/setup-cinemachine-environment.html)
- [Pre-built Cinemachine Cameras — Cinemachine 3.1](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/ui-ref-pre-built-cameras.html)
- [Sprites — Unity 6000.3 Manual](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite)
- [Import images as sprites — Unity 6000.3 Manual](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/import-images-sprites)
- [Sprite (2D and UI) texture import settings — Unity 6000.3 Manual](https://docs.unity.com/en-us/engine/6000.3/manual/materials-and-shaders/textures/textures-reference/texture-type-sprite)
- [Sprite Renderer component reference — Unity 6000.3 Manual](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/sprite-renderer-reference)
- [Sprite Editor reference — Unity 6000.3 Manual](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/sprite-editor-window-reference/reference)
- [DefaultExecutionOrder — Unity 6000.3 Scripting API](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/defaultexecutionorder)
- [Script Execution Order settings — Unity 6000.3 Manual](https://docs.unity.com/en-us/engine/6000.3/manual/unity-editor/editor-settings-reference/comp-manager-group/class-mono-manager)
- [Dynamic Rigidbody 2D properties — Unity 6000.3 Manual](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/2d-physics/rigidbody-2d/body-types/dynamic-body-type/reference)

This post was written after reading
[패럴랙스 스크롤링(Parallax Scrolling)](https://gdmc-total.tistory.com/38),
posted on GDMC's dev journal on September 4, 2025 (in Korean). The starting
point — building parallax from Position Constraint and Weight alone — comes from
that post.
