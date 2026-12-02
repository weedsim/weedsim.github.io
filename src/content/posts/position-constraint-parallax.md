---
pubDatetime: 2026-12-02T12:00:00+09:00
title: "Position Constraint 패럴랙스는 언제 계산되는지 문서에 없다"
lang: ko
translationKey: position-constraint-parallax
featured: false
draft: false
tags:
  - Unity
  - 2D
  - 카메라
  - Cinemachine
  - C#
description: "코드 없이 Position Constraint의 Weight만으로 2D 패럴랙스 배경을 만드는 글을 보고 Unity 6000.3 문서와 맞춰봤다. Weight가 곧 패럴랙스 계수라는 건 문서로 설명된다. 그런데 Constraint가 프레임의 어디서 평가되는지는 문서에 없고, 카메라를 LateUpdate에서 움직이는 Cinemachine과 함께 쓰면 그 빈칸이 문제가 된다."
---

2D 횡스크롤 배경을 어떻게 깔지 찾아보다가 GDMC님의 개발 일지에 올라온
[패럴랙스 스크롤링 글](https://gdmc-total.tistory.com/38)을 봤다. 코드를 한
줄도 쓰지 않는 방식이라 눈에 띄었다. 배경을 하늘·산·나무·풀처럼 층으로
나누고, 층마다 **Position Constraint** 컴포넌트를 붙여 카메라를 소스로 건
다음, `Weight`만 다르게 준다. 원문의 설명으로는 1이면 소스와 똑같이 따라붙고,
0.9쯤이면 멀리 있는 층처럼 천천히, 0.1 근처면 가까운 층처럼 빠르게 움직인다.

이 방식이 돌아간다는 것 자체는 Unity 문서로 설명이 된다. 그래서 이 글은
그것을 다시 하는 대신 **원문이 다루지 않은 세 가지**를 Unity 6000.3 LTS 문서로
따라가 봤다. Weight가 왜 그대로 패럴랙스 계수가 되는지, 세로 방향은 어떻게
되는지, 그리고 Constraint가 프레임의 **언제** 계산되는지. 마지막 것은 문서에
답이 없다.

기준은 **Unity 6000.3**, Cinemachine은 6000.3용으로 릴리스된 **3.1.8**이다.
뒤쪽의 「준비물」에는 필요한 패키지와 스프라이트 설정을, 「어디에 왜 쓰나」에는
두 방법(Position Constraint, 스크립트)을 실제 씬에 적용하는 순서를 적어뒀다.
바로 작업하려면 그쪽부터 봐도 된다.

## 목차

## Weight가 곧 패럴랙스 계수다

Position Constraint 매뉴얼은 Weight의 양 끝을 이렇게 정의한다.

> A weight of 1 causes the Constraint to move this GameObject at the same rate
> as its source GameObjects.
>
> A weight of 0 removes the effect of the Constraint completely.

— Unity 6000.3 Manual, Position Constraint component

소스가 카메라라면 이 두 줄이 패럴랙스의 양 끝이다.

- **Weight 1** — 레이어가 카메라와 같은 속도로 움직인다. 화면 위에서는 **멈춰
  있다.** 무한히 먼 하늘이나 달이 이렇게 보인다.
- **Weight 0** — Constraint가 없는 것과 같다. 레이어는 월드에 박혀 있고, 화면
  위에서는 카메라 이동만큼 **그대로 지나간다.** 캐릭터가 서 있는 지면과 같은
  깊이다.

그 사이는 화면 위 속도가 대략 `(1 − Weight) × 카메라 이동량`이 되는 구간이다.
그래서 원문의 "0.9는 멀리, 0.1은 가까이"는 맞는 방향이다. 다만 **중간 값에서
위치를 정확히 어떻게 섞는지의 공식은 문서에 적혀 있지 않다.** 문서가 보장하는
것은 양 끝과, Weight가 모든 소스에 걸린다는 것뿐이다.

> This weight affects all source GameObjects.

원문에서 하나 헷갈리는 데가 있다. 설정 단계에서는 소스를 "화면을 비춰주는
카메라"로 걸어놓고, Weight 설명에서는 1이면 "캐릭터와 동일하게 붙어다닌다"고
적었다. 카메라가 캐릭터를 따라가는 게임이라면 결과는 비슷해 보이지만, 계수의
기준은 **소스로 건 오브젝트**다. 소스가 캐릭터면 캐릭터가 점프할 때도 배경이
같이 뛴다. 패럴랙스는 시점의 이동이므로 소스는 카메라여야 한다.

### Activate가 오프셋을 잡아두는 이유

Weight 1인 하늘이 카메라 위치로 순간이동하지 않는 것은 `Activate` 덕분이다.

> Activate saves the current offset from the source GameObjects in Position At
> Rest and Position Offset, then enables Is Active and Lock.

에디터에서 배경을 원하는 자리에 놓고 Activate를 누르면, 지금의 차이가
`Position Offset`으로 저장된다. 반대로 `Zero`는 그 오프셋을 지우고 오브젝트를
소스 위치로 붙여버린다.

> Sets the position of the constrained GameObject to the source GameObjects.

`Lock`은 플레이 중에 건드릴 이유가 없다. 문서가 그렇게 적는다.

> This property has no effect in Play mode.

## 세로 방향은 Freeze Position Axes로 끊는다

원문은 가로 이동만 다룬다. 그런데 Position Constraint는 기본적으로 X·Y·Z를
모두 제어한다. 카메라가 점프하는 캐릭터를 따라 위아래로 움직이면 배경도 같은
Weight로 위아래로 끌려간다. 이것을 원하지 않으면 축을 끊는다.

> Enable X, Y, or Z to allow the Constraint to control the corresponding axes.

— Freeze Position Axes

체크를 **켠 축만** Constraint가 움직인다. 이름이 "Freeze"라서 반대로 읽기
쉬운데, 켜진 축이 고정되는 게 아니라 **켜진 축이 제어된다.** 꺼진 축은 다음
값으로 돌아간다.

> The X, Y, and Z values to use when Weight is 0 or when the corresponding
> Freeze Position Axes is not enabled.

— Position At Rest

정리하면 선택지는 셋이다.

| 원하는 것 | Freeze Position Axes | 결과 |
| --- | --- | --- |
| 가로만 패럴랙스 | X만 켬 | Y는 `Position At Rest`에 고정, 지평선이 안 흔들림 |
| 세로도 같은 계수 | X, Y 켬 | 점프할 때 배경도 같은 비율로 따라감 |
| 세로는 다른 계수 | 불가 | Weight가 하나라 축마다 다르게 못 준다 |

마지막 줄이 Constraint 방식의 한계다. **Weight는 컴포넌트에 하나**라서, 가로는
0.8로 따라가고 세로는 화면에 고정하는 식의 조합은 만들 수 없다.

## Constraint는 언제 계산되는가: 문서에 없다

여기가 원문이 건드리지 않은 핵심이다.

카메라를 따라가는 코드는 `LateUpdate`에 두라는 게 Unity 문서의 오래된 권고다.

> LateUpdate is called after all Update functions have been called. This is
> useful to order script execution. For example a follow camera should always
> be implemented in LateUpdate because it tracks objects that might have moved
> inside Update.

— Unity 6000.3 Scripting API, MonoBehaviour.LateUpdate

Cinemachine도 기본적으로 그 근처에서 카메라를 옮긴다. `CinemachineBrain`의
`Update Method`는 네 가지이고, 권장값은 Smart Update다.

| Update Method | 공식 설명 |
| --- | --- |
| Fixed Update | "Synchronize CinemachineCamera update with the Physics module, in FixedUpdate." |
| Late Update | "In MonoBehaviour LateUpdate." |
| Smart Update | "Update each CinemachineCamera according to how its target is updated. This is the recommended setting." |
| Manual Update | "CinemachineCameras do not update automatically." |

그렇다면 질문은 이것이다. **카메라가 LateUpdate에서 움직인 뒤, 같은 프레임 안에
Position Constraint가 그 새 위치를 읽는가?** 읽으면 배경이 카메라와 딱 맞고,
못 읽으면 배경이 한 프레임 늦은 카메라 위치를 따라간다.

Constraints 개요 페이지가 시점에 대해 말하는 것은 이것뿐이다.

> When updating the GameObject, Unity evaluates Constraint components from
> first to last as they appear in the Inspector window.

한 오브젝트 안에서 **Constraint끼리의** 순서는 적혀 있다. 그런데 그것이
`Update`·`LateUpdate`·애니메이션과 비교해 **프레임의 어디에** 오는지는 적혀
있지 않다. 6000.3의 이벤트 함수 실행 순서 매뉴얼 페이지도 텍스트로는
Constraint를 언급하지 않는다.

그러니 이 부분은 **문서로 보장할 수 없다.** 확인된 것만 적으면 이렇다.

- 카메라를 LateUpdate나 Cinemachine으로 움직이는 구성에서, Position Constraint
  배경이 같은 프레임의 카메라 위치를 쓴다는 **문서상 근거는 없다.**
- 반대로 한 프레임 늦는다는 근거도 없다. 직접 돌려서 배경 가장자리가 떨리는지
  봐야 한다.
- 떨림이 보이면 Constraint 설정으로 고칠 방법은 문서에 없다. **계산 시점을 직접
  쥐는 스크립트**로 옮기는 게 출구다. 아래 예시가 그 방식이다.

### 카메라가 물리 대상을 따라갈 때

떨림의 원인이 배경이 아니라 카메라 쪽일 때도 있다. 캐릭터가 `Rigidbody2D`로
움직이면 위치가 바뀌는 건 `FixedUpdate` 주기다.

> Unlike MonoBehaviour.Update(), which is called once per rendered frame,
> FixedUpdate may be called zero, one, or multiple times per frame depending on
> the frame rate and simulation needs.

— Unity 6000.3 Scripting API, MonoBehaviour.FixedUpdate

렌더 프레임이 물리 스텝보다 잦으면 캐릭터가 어떤 프레임에서는 안 움직이고
어떤 프레임에서는 몰아서 움직인다. `Rigidbody2D.interpolation`의 설명이 바로
이 증상이다.

> It can be useful to switch this on when the graphics update is much more
> frequent than the physics update because the object can appear to move along
> in jerky "hops" rather than having smooth motion.

— Unity 6000.3 Scripting API, Rigidbody2D.interpolation

| RigidbodyInterpolation2D | 공식 설명 |
| --- | --- |
| None | "Do not apply any smoothing to the object's movement." |
| Interpolate | "Smooth movement based on the object's positions in previous frames." |
| Extrapolate | "Smooth an object's movement based on an estimate of its position in the next frame." |

캐릭터가 띄엄띄엄 움직이면 카메라도 띄엄띄엄 따라가고, 패럴랙스 배경은 그것을
계수만큼 증폭해서 보여준다. 배경이 떨리면 **캐릭터의 interpolation부터** 켜보는
게 순서다. `CinemachineBrain.UpdateMethod`의 API 설명도 같은 방향을 가리킨다.

> Depending on how the target GameObjects are animated, adjust the update
> method to minimize the potential jitter.

## 무한 반복은 Constraint로 안 된다

원문은 배경이 끝나는 지점을 다루지 않는다. Position Constraint는 위치를
비율로 따라가게 할 뿐, **일정 거리마다 레이어를 되돌리는** 기능이 없다. 맵이
배경 이미지보다 길면 언젠가 가장자리가 보인다.

되돌리려면 레이어의 폭을 알아야 한다. `Renderer.bounds`가 월드 공간 폭을 준다.

> The bounding box of the renderer in world space.
>
> This is the axis-aligned bounding box fully enclosing the object in world
> space.

— Unity 6000.3 Scripting API, Renderer.bounds

같은 이미지를 좌우로 하나씩 더 붙여두고, 카메라와 레이어 중심의 거리가 한
장의 폭을 넘으면 레이어를 한 장만큼 옮긴다. 좌우가 이어지게 그린 이미지라면
옮긴 순간이 보이지 않는다.

이미지 한 장을 넓게 반복하는 방법도 있다. `SpriteRenderer.drawMode`를
`Tiled`로 두는 것이다.

> the corners will remain unscaled while the other sections will be repeated
> instead of stretched.

— Unity 6000.3 Scripting API, SpriteDrawMode.Tiled

이때 그릴 넓이는 `SpriteRenderer.size`로 정하는데, 이 값은 Sliced·Tiled
모드에서만 쓰인다. Tiled는 9-slice 기반이라 `Sprite.border`를 기준으로 어디를
반복할지 정한다. Sprite Renderer 매뉴얼도 같은 조건을 단다.

> Repeats the sprite texture to fill the new dimensions of the sprite. Use this
> option only if you 9-slice the sprite.

— Unity 6000.3 Manual, Sprite Renderer component reference (Draw Mode: Tiled)

경계를 안 잡은 배경 스프라이트에 쓰기 전에 Sprite Editor에서 border를 확인해야
한다.

## 준비물: 패키지와 스프라이트 설정

두 방법 모두 Unity 6000.3 기준으로 이것만 있으면 된다.

| 무엇 | 언제 필요한가 | 설치 여부 확인 |
| --- | --- | --- |
| 2D Sprite 패키지 | 스프라이트를 쓰는 모든 경우 | 텍스처 Import Settings에 **Open Sprite Editor** 버튼이 보이면 설치됨, **Install 2D Sprite Package** 버튼이 보이면 미설치 |
| Cinemachine 3.1.8 (`com.unity.cinemachine`) | 방법 B의 Cinemachine 버전, 카메라를 Cinemachine으로 움직일 때 | Package Manager에서 설치. 6000.3용 릴리스는 3.1.8 |
| Position Constraint | 방법 A | 별도 설치 없음. 매뉴얼의 추가 절차가 Add Component에서 검색해 넣는 것뿐이고 패키지 언급이 없다 |

2D Sprite 패키지는 스프라이트 문서가 맨 앞에 전제로 둔다.

> To use sprites, make sure the 2D Sprite package is installed in your project.

— Unity 6000.3 Manual, Sprites

2D 템플릿으로 만든 프로젝트라면 이미 들어 있는 경우가 많지만, 3D나 URP
템플릿에서 시작했다면 위 표의 버튼으로 확인하는 게 빠르다.

Cinemachine은 6000.3에서 아직 Package Manager로 설치하는 패키지다. 버전은 패키지
목록 페이지가 못박아 둔다.

> Package version 3.1.8 is released for Unity Editor version 6000.3.

Cinemachine 3.1 매뉴얼은 이후 버전에서 설치 방식이 바뀐다고 적는다. 6000.3
기준 작업에는 해당하지 않지만, 나중에 버전을 올리면 Package Manager에서 안
보이는 이유가 이것이다.

> In Unity 6.6 and later, Cinemachine is a core package that's distributed with
> your Unity Editor, so Cinemachine 3 isn't available in the Package Manager.

### 배경 스프라이트 임포트와 그리는 순서

레이어용 이미지는 임포트할 때 세 가지를 맞춘다.

- **Texture Type: Sprite (2D and UI).** 2D 프로젝트는 자동으로 잡힌다.

  > In a 2D project, Unity automatically sets Texture Type to Sprite (2D and
  > UI) when you import an image.

- **Pixels Per Unit.** 한 월드 단위에 몇 픽셀을 넣을지다. 레이어마다 다르면 같은
  해상도로 그린 그림이 서로 다른 크기로 깔리므로, 레이어 이미지끼리는 같은 값으로
  맞춰두는 게 편하다.

  > The number of pixels of width/height in the Sprite image that correspond to
  > one distance unit in world space.

- **Tiled로 반복할 이미지라면 Border.** Sprite Editor에서 L·R·T·B를 잡는다.
  하늘처럼 통째로 반복할 이미지라면 테두리를 0으로 두면 된다.

레이어가 그려지는 앞뒤는 Sprite Renderer의 정렬 값이 정한다. Z 위치가 아니다.

| 속성 | 공식 설명 |
| --- | --- |
| Sorting Layer | "Sets which layer the sprite belongs to, which determines when Unity renders it." |
| Order in Layer | "Sets which sublayer the sprite belongs to within its Sorting Layer. Unity renders lower values before higher values." |

같은 Sorting Layer 안에서 **먼 층일수록 Order in Layer를 낮게** 준다. 하늘 0,
먼 산 10, 나무 20, 풀 30처럼 간격을 두면 나중에 층을 끼워 넣기 쉽다.

## 어디에 왜 쓰나

### 방법 A: Position Constraint로 깔기

코드 없이 Inspector만으로 끝나는 방법이다. 원문이 쓴 방법을 단계로 풀면 이렇다.

1. **레이어 오브젝트를 만든다.** 층마다 Sprite Renderer가 붙은 오브젝트를 하나씩
   두고, 위 순서대로 Order in Layer를 준다.
2. **Position Constraint를 붙인다.** 레이어를 선택하고 Add Component에서
   검색한다.

   > click Add Component search for the type of Constraint you want to add, and
   > click it to add it.

3. **소스에 카메라를 넣는다.** Hierarchy의 Main Camera를 Sources 목록으로
   끌어다 놓는다. Cinemachine을 쓰는 씬이라면 Cinemachine Camera가 아니라
   **Brain이 붙은 Unity Camera**를 넣는다. 화면을 실제로 그리는 쪽이 그
   카메라다.

   > drag that GameObject from the Hierarchy (or from the Scene view) into the
   > Sources list.

4. **Weight를 정한다.** 하늘 `1`, 먼 산 `0.9`, 나무 `0.6`, 풀 `0.3`쯤에서
   시작해 Play 모드에서 눈으로 맞춘다. 숫자는 출발점일 뿐, 문서가 정한 값이
   아니다.
5. **Freeze Position Axes는 X만 켠다.** 세로까지 따라가게 하려면 Y도 켠다.
6. **배경을 제자리에 놓고 Activate를 누른다.** 갓 붙인 Constraint는 꺼져 있다.

   > When you add a Constraint component to a GameObject, the Constraint is
   > inactive and unlocked by default.

   Activate를 누르면 지금 카메라와의 차이가 Position Offset에 저장되고 Is
   Active·Lock이 켜진다. `Zero`를 누르면 배경이 카메라 위치로 붙어버리니 주의한다.

7. **Play 모드에서 카메라를 움직여 본다.** 배경 가장자리가 떨려 보이면 방법 B로
   옮긴다.

### 스크립트로 옮긴 패럴랙스 레이어

Position Constraint의 Weight와 **같은 의미**의 계수를 쓰되, 세 가지 빈칸을
메운다. 축마다 다른 계수, 무한 반복, 그리고 **계산 시점**이다.

카메라 쪽 준비부터 한다. Cinemachine 3.1에는 2D용 프리셋 카메라가 있다.
`GameObject > Cinemachine > Targeted Cameras > 2D Camera`로 만들면 2D에 맞는
Position Composer가 미리 붙는다. 첫 Cinemachine Camera를 만들 때 Brain도
자동으로 붙는다.

> Unity automatically adds a Cinemachine Brain to the Unity Camera

— Cinemachine 3.1 Manual, Set up a basic Cinemachine environment

만든 카메라의 Tracking Target에 플레이어를 넣으면 카메라 쪽 준비는 끝이다.

계산 시점은 Cinemachine이 있으면 `CinemachineCore.CameraUpdatedEvent`에
건다. API 문서의 설명은 이렇다.

> This event will fire after a brain updates its Camera

— Cinemachine 3.1 API, CinemachineCore.CameraUpdatedEvent

타입은 `CinemachineCore.BrainEvent`이고, 이것은
`UnityEvent<CinemachineBrain>`이다. 그래서 핸들러가 어느 브레인이 갱신됐는지를
받는다.

아래 스크립트는 `using Unity.Cinemachine;`이 있어서 **Cinemachine 패키지가 없으면
컴파일되지 않는다.** Cinemachine이 없는 프로젝트용은 그 뒤에 따로 둔다. 파일
이름은 클래스 이름과 같은 `ParallaxLayer.cs`로 저장한다.

```csharp
using Unity.Cinemachine;
using UnityEngine;

/// <summary>
/// 카메라 이동량에 계수를 곱해 배경 레이어를 움직인다.
/// 계수의 의미는 Position Constraint의 Weight와 같다.
/// 1 = 카메라와 같이 움직여 화면에 고정(가장 먼 층), 0 = 월드에 고정(전경과 같은 깊이).
/// Cinemachine 3.1 패키지가 필요하다.
/// </summary>
[DefaultExecutionOrder(ParallaxLayer.RunAfterCameraScripts)]
[RequireComponent(typeof(SpriteRenderer))]
public class ParallaxLayer : MonoBehaviour
{
    // 브레인이 없는 카메라일 때의 LateUpdate 경로를 기본 순서의 스크립트보다 뒤로 미룬다.
    public const int RunAfterCameraScripts = 100;

    private const float ScreenLocked = 1f;
    private const float WorldLocked = 0f;

    [Header("Parallax")]
    [Tooltip("가로 계수. 1이면 화면에 고정, 0이면 월드에 고정")]
    [Range(WorldLocked, ScreenLocked)]
    [SerializeField] private float _factorX = 0.5f;

    [Tooltip("세로 계수. 점프할 때 지평선이 흔들리는 게 싫으면 1로 둔다")]
    [Range(WorldLocked, ScreenLocked)]
    [SerializeField] private float _factorY = ScreenLocked;

    [Header("Loop")]
    [Tooltip("좌우로 무한 반복한다. 좌우가 이어지게 그린 이미지와, 양옆에 같은 이미지를 붙인 자식이 필요하다")]
    [SerializeField] private bool _loopX = true;

    [Header("Camera")]
    [Tooltip("비워두면 Camera.main을 쓴다")]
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

        // 가운데 한 장의 월드 폭. 양옆 자식은 이 폭만큼 떨어뜨려 둔다.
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

    // 카메라에 브레인이 없을 때만 쓴다. 카메라를 움직이는 스크립트보다 뒤에 돌아야 한다.
    private void LateUpdate()
    {
        if (!_isDrivenByCinemachine)
        {
            FollowCamera();
        }
    }

    // 브레인이 카메라를 옮긴 직후에 불린다. 씬에 브레인이 여럿이면 내 카메라 것만 받는다.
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

    // 카메라가 한 장 폭 이상 벗어나면 레이어를 한 장만큼 카메라 쪽으로 옮긴다.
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

몇 가지를 짚어둔다.

- **이동량(delta) 방식이다.** 카메라 위치에 계수를 곱해 대입하지 않고, 지난번
  이후 움직인 만큼만 더한다. 에디터에서 놓은 자리가 그대로 시작점이 되므로
  Position Constraint의 Activate와 같은 역할을 한다.
- **`CameraUpdatedEvent`가 한 프레임에 몇 번 불리는지는 문서에 없다.**
  브레인을 Fixed Update로 두면 카메라가 `FixedUpdate`에서 갱신되고,
  `FixedUpdate`는 프레임당 0번에서 여러 번까지 불린다. 그래서 횟수에 기대지
  않게 짰다. delta 방식은 몇 번 불리든 누적 이동량이 같다.
- `_targetCamera`, `brain.OutputCamera`는 `UnityEngine.Object`라서
  `?.`나 `??`를 쓰지 않고 `== null`·`==`로 비교했다. Unity 오브젝트는 파괴된
  뒤에도 C# 참조가 남아 있어서, `?.`는 그 상태를 null로 보지 않는다. 일반 C#
  객체라면 `?.`를 써도 된다.
- 반복용 자식은 가운데 스프라이트와 같은 이미지를 `±_tileWidth` 위치에 둔다.
  `Renderer.bounds`는 렌더러 하나의 바운드라서 자식은 폭 계산에 섞이지 않는다.

### Cinemachine 없이 쓰는 버전

카메라를 직접 짠 스크립트로 움직이는 프로젝트라면 Cinemachine 참조를 걷어낸 이
버전을 쓴다. `SimpleParallaxLayer.cs`로 저장한다.

```csharp
using UnityEngine;

/// <summary>
/// Cinemachine 없이 쓰는 패럴랙스 레이어. 계수의 의미는 ParallaxLayer와 같다.
/// 카메라를 LateUpdate에서 움직이는 스크립트보다 뒤에 돌도록 실행 순서를 늦춘다.
/// </summary>
[DefaultExecutionOrder(SimpleParallaxLayer.RunAfterCameraScripts)]
[RequireComponent(typeof(SpriteRenderer))]
public class SimpleParallaxLayer : MonoBehaviour
{
    public const int RunAfterCameraScripts = 100;

    private const float ScreenLocked = 1f;
    private const float WorldLocked = 0f;

    [Header("Parallax")]
    [Tooltip("가로 계수. 1이면 화면에 고정, 0이면 월드에 고정")]
    [Range(WorldLocked, ScreenLocked)]
    [SerializeField] private float _factorX = 0.5f;

    [Tooltip("세로 계수. 점프할 때 지평선이 흔들리는 게 싫으면 1로 둔다")]
    [Range(WorldLocked, ScreenLocked)]
    [SerializeField] private float _factorY = ScreenLocked;

    [Header("Loop")]
    [Tooltip("좌우로 무한 반복한다")]
    [SerializeField] private bool _loopX = true;

    [Header("Camera")]
    [Tooltip("비워두면 Camera.main을 쓴다")]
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

`[DefaultExecutionOrder]`를 붙인 이유는, 같은 `LateUpdate` 안에서도 스크립트끼리의
순서가 정해져 있지 않기 때문이다.

> When multiple scripts have either the same configured execution order or the
> default execution order, the order of execution between them is not
> deterministic.

— Unity 6000.3 Scripting API, DefaultExecutionOrder

값이 클수록 늦게 돈다. 순서를 따로 정하지 않은 스크립트는 음수와 양수 사이의
기본 슬롯에서 돌므로, `100`을 주면 기본 순서로 도는 카메라 스크립트보다 뒤에 온다.

> Scripts are executed in order from lowest first to highest last, for example:
> -200, -100, -50, 50, 100, 200.

카메라 스크립트에 이미 양수 순서를 줬다면 그보다 큰 값으로 바꾼다. 같은 설정은
`Edit > Project Settings > Script Execution Order`에서도 할 수 있는데, 둘이 다르면
Project Settings 쪽이 이긴다고 문서가 적는다.

### 씬에 붙이는 순서

두 스크립트 모두 붙이는 방법은 같다.

1. **레이어 구조를 만든다.** 층마다 부모 오브젝트 하나(Sprite Renderer +
   스크립트)를 두고, 무한 반복할 층이면 같은 스프라이트를 쓴 자식 둘을 왼쪽·
   오른쪽에 붙인다. 부모의 Scale을 `1`로 두면 자식의 Local Position X에
   `±스프라이트 월드 폭`을 그대로 넣으면 된다. 자식의 Order in Layer는 부모와
   같게 준다.

   ```
   Background
   ├─ Sky        (SpriteRenderer, ParallaxLayer: X 1.0, Y 1.0, Loop 끔)
   ├─ Mountains  (SpriteRenderer, ParallaxLayer: X 0.9, Y 1.0)
   │  ├─ Left    (SpriteRenderer, Local X = -폭)
   │  └─ Right   (SpriteRenderer, Local X = +폭)
   ├─ Trees      (ParallaxLayer: X 0.6) + Left/Right
   └─ Grass      (ParallaxLayer: X 0.3) + Left/Right
   ```

2. **스크립트를 붙이고 계수를 넣는다.** 방법 A의 Weight와 같은 값에서 시작한다.
   카메라 칸을 비우면 `Camera.main`을 쓰므로, 화면을 그리는 카메라에
   `MainCamera` 태그가 붙어 있어야 한다.
3. **레이어에 Position Constraint가 남아 있으면 지운다.** 둘이 같은 위치를 쓰면
   어느 쪽이 이길지 정해지지 않는다.
4. **플레이어가 Rigidbody 2D로 움직이면 Interpolate를 켠다.** Inspector의 해당
   항목은 이렇게 설명된다.

   > Define how the GameObject's movement is interpolated between physics
   > updates. Tip: This is useful when motion tends to be jerky.

5. **Play 모드에서 점검한다.** 아래 표로 증상을 확인한다.

| 증상 | 확인할 것 |
| --- | --- |
| 배경이 전혀 안 움직인다 | 계수가 모두 `1`인지, 카메라 칸이 엉뚱한 오브젝트인지 |
| 배경이 화면 밖으로 밀려나며 끝이 보인다 | 반복 자식이 양옆에 있는지, `_loopX`가 켜졌는지 |
| 반복 경계에서 틈이나 겹침이 보인다 | 자식의 Local X가 폭과 정확히 같은지, 부모 Scale이 `1`인지 |
| 가장자리가 떨린다 | 플레이어 Interpolate, 브레인의 Update Method, 실행 순서 |
| 점프할 때 지평선이 출렁인다 | 세로 계수를 `1`로 |

### Position Constraint와 스크립트 중 고르기

| 상황 | 고를 것 | 이유 |
| --- | --- | --- |
| 화면 몇 개 분량의 짧은 맵, 가로만 | Position Constraint | 코드가 없고 Inspector에서 Weight만 만지면 된다 |
| 배경 가장자리가 떨려 보인다 | 스크립트 | Constraint의 평가 시점은 문서에 없어 조정할 수단이 없다 |
| 가로·세로 계수가 달라야 한다 | 스크립트 | Constraint의 Weight는 하나다 |
| 맵이 배경보다 길다 | 스크립트 | Constraint에는 되돌리는 기능이 없다 |

먼저 Position Constraint로 빠르게 깔아보고, 떨림이 보이거나 맵이 길어지면
스크립트로 옮기는 순서가 손이 덜 간다.

### 쓰지 말아야 할 자리

- **카메라가 회전하거나 줌하는 장면.** 위 계산은 카메라의 평행 이동만 본다.
  오소그래픽 사이즈가 바뀌면 화면 위 배경 크기가 같이 바뀌고, 그건 이 계수로
  보정되지 않는다.
- **Z 깊이로 정렬하는 3D 카메라.** 원근 카메라라면 레이어를 실제로 멀리 두는
  것만으로 시차가 생긴다. 이 스크립트를 겹쳐 쓰면 시차가 두 번 들어간다.
- **같은 레이어에 Constraint와 스크립트를 둘 다.** 둘 다 위치를 쓰므로 어느
  쪽이 이길지는 평가 순서에 달렸고, 그 순서가 바로 문서에 없는 부분이다.

## 정리

- Position Constraint의 Weight는 그대로 패럴랙스 계수로 읽힌다. **1은 화면에
  고정된 가장 먼 층, 0은 월드에 고정된 전경.** 문서가 보장하는 건 이 양 끝이고,
  중간 값을 섞는 공식은 적혀 있지 않다.
- 소스는 캐릭터가 아니라 **카메라**여야 한다.
- 세로 방향은 **Freeze Position Axes**로 끊는다. 이름과 달리 켠 축이 제어된다.
  Weight가 하나라서 축마다 다른 계수는 줄 수 없다.
- **Constraint가 프레임의 어디서 평가되는지는 6000.3 문서에 없다.** 문서에
  있는 건 한 오브젝트 안 Constraint끼리의 순서뿐이다. Cinemachine이 카메라를
  LateUpdate 쪽에서 옮기는 구성에서 같은 프레임 동기화는 보장되지 않는다.
- 배경이 떨리면 캐릭터 `Rigidbody2D`의 interpolation부터 보고, 그래도 남으면
  `CinemachineCore.CameraUpdatedEvent`에서 계산하는 스크립트로 옮긴다.
- 무한 반복은 Constraint로 안 된다. `Renderer.bounds` 폭만큼 되돌리거나
  `SpriteDrawMode.Tiled`로 넓게 그린다.
- 준비물은 **2D Sprite 패키지**와, 스크립트를 Cinemachine에 맞출 때의
  **Cinemachine 3.1.8**이다. Position Constraint는 따로 설치할 게 없다.
- 층의 앞뒤는 Z가 아니라 **Sorting Layer·Order in Layer**로 정한다. 먼 층일수록
  낮게.
- Cinemachine 없이 `LateUpdate`로 계산할 때는 `[DefaultExecutionOrder]`로
  카메라 스크립트보다 뒤에 돌게 한다. 같은 순서끼리는 실행 순서가 정해져 있지
  않다.

---

### 참고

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

이 글은 GDMC님의 개발 일지에 2025년 9월 4일 올라온
[패럴랙스 스크롤링(Parallax Scrolling)](https://gdmc-total.tistory.com/38)을
보고 썼다. Position Constraint와 Weight만으로 패럴랙스를 만든다는 출발점은
그 글에서 가져왔다.
