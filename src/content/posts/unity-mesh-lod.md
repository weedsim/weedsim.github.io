---
pubDatetime: 2026-12-03T13:00:00+09:00
title: "Mesh LOD는 정점 버퍼를 그대로 두고 인덱스만 줄인다"
lang: ko
translationKey: unity-mesh-lod
featured: false
draft: false
tags:
  - Unity
  - 그래픽스
  - 렌더링
  - 최적화
  - C#
description: "일반 LOD를 찾아보다 연관 검색으로 Mesh LOD 소개 페이지를 읽었다. Mesh LOD는 LOD마다 메시를 따로 두지 않고 원본 메시의 인덱스 버퍼에 LOD를 쌓는다. 그래서 정점 버퍼와 스키닝, 머티리얼은 LOD0 그대로다. 그리고 6000.3 LTS 문서에는 6000.6 페이지에 없는 제약이 두 줄 더 있다."
---

일반 LOD, 그러니까 LOD Group으로 거리마다 다른 메시를 갈아 끼우는 방식을 찾아보던
중이었다. 연관 검색에 **Mesh LOD**가 같이 떴다. 처음 보는 이름이라 들어가 본 곳이
Unity 6000.6 매뉴얼의 [Mesh LOD 소개 페이지](https://docs.unity.com/ko-kr/engine/6000.6/manual/analysis/graphics-performance-profiling/lod/mesh-lod/mesh-lod-introduction)다.
주소는 `ko-kr`인데, 메뉴만 한국어고 본문은 영문 원문 그대로다.

읽어 보면 이름은 LOD인데 LOD Group과는 하는 일이 다르다. LOD Group은 LOD마다 메시를
**통째로** 따로 두고 GameObject를 바꿔 그린다. Mesh LOD는 메시 하나 안에 LOD를 넣어
두고, 그릴 **삼각형 범위만** 바꾼다. 이 차이에서 나머지가 다 나온다.

- 정점 버퍼는 LOD0 것을 그대로 쓴다. 메모리에서 줄어드는 게 아니라 인덱스 버퍼가
  늘어난다.
- 스킨드 메시는 LOD가 몇이든 LOD0 기준으로 변형된다.
- 머티리얼과 렌더러 설정은 LOD별로 바꿀 수 없다.

또 하나는 버전이다. 내가 읽은 건 6000.6 페이지지만 지금 프로젝트는 **6000.3 LTS**에
있다. 같은 페이지의 6000.3판을 열어 보니, 6000.6판에 없는 제약이 두 줄 더 있었다.
이 글은 6000.3 LTS 기준으로 쓰고, 6000.6과 다른 곳은 따로 적는다.

실제로 켜서 쓰는 순서는 [준비물](#준비물-버전과-설정)과
[어디에 왜 쓰나](#어디에-왜-쓰나)에 모았다.

## 목차

## LOD가 메시 안에 들어간다

소개 페이지의 첫 문단이 정의다.

> Mesh LOD reduces the number of polygons Unity has to draw and provides automatic
> LOD creation. Mesh LOD creates LODs automatically on model import and stores each
> LOD in the index buffer of the original mesh.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

LOD를 **원본 메시의 인덱스 버퍼에** 넣는다는 게 핵심이다. 생성기 페이지가 그 뜻을
풀어 적는다.

> All LODs reuse the same vertex buffer.
>
> The generator doesn't add any new vertices.
>
> Each subsequent LOD contains approximately half the number of indices as the
> previous one.
>
> — Unity Manual 6000.3, *Mesh LOD generator*

정점은 그대로 두고, 그 정점들을 잇는 삼각형 목록만 LOD마다 하나씩 더 쌓는다. 다음
LOD로 갈 때마다 인덱스 수는 대략 절반이 된다.

LOD Group과 비교하면 이렇다. 같은 페이지가 LOD Group의 비용을 이렇게 적는다.

> With LOD Group, Unity has to store a complete mesh with both the vertex and the
> index buffer for each LOD as well as extra GameObjects and components.
>
> — Unity Manual 6000.3, *Mesh LOD generator*

| | LOD Group | Mesh LOD |
|---|---|---|
| LOD 저장 | LOD마다 메시 하나 (정점 + 인덱스) | 원본 메시의 인덱스 버퍼 안 |
| 정점 버퍼 | LOD마다 따로 | LOD0 것을 공유 |
| 오브젝트 구성 | LOD마다 자식 GameObject와 렌더러 | 렌더러 하나 그대로 |
| LOD 만들기 | 외부 툴에서 LOD 메시를 직접 만든다 | 임포트할 때 자동 생성 |
| LOD별 머티리얼 | 가능 | 불가 |

LOD Group 쪽 칸은 LOD 개요 페이지의 비교표와 LOD Group 설정 페이지에서 가져왔다.

> Requires manual authoring of each LOD mesh in an external tool.
>
> — Unity Manual 6000.3, *Level of detail (LOD)*, LOD Group 행

> Add child GameObjects for the LOD levels you want, each containing the Renderer
> components for that LOD level.
>
> — Unity Manual 6000.3, *Configure LOD Group*

### 메모리는 줄지 않고 늘어난다

"LOD"라는 말에서 메모리 절약을 떠올리기 쉽다. 하지만 Mesh LOD가 아끼는 건 **그릴
삼각형 수**다. 메모리는 원본보다 조금 늘어난다. 늘어나는 상한도 문서에 있다.

> The maximum increase in size of the original index buffer is 100%.
>
> — Unity Manual 6000.3, *Mesh LOD generator*

인덱스가 LOD마다 절반씩 줄어드니 다 더해도 원본 인덱스 수의 두 배를 넘지 않는다는
뜻이다. LOD Group처럼 메시를 몇 벌 더 들고 있는 것보다는 작다. 그래도 **원본보다
늘어나는 건 맞다.** 소개 페이지도 줄이는 대상을 "geometry를 그리는 작업"으로 한정한다.

> Unity does not create new GameObjects or components. This means that the Mesh LOD
> feature only optimizes the workload for rendering geometry, and does not provide
> options for configuring material or Mesh Renderer settings for less detailed LODs.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

## 정점에 걸린 비용은 LOD0 그대로다

정점 버퍼를 공유한다는 건, 정점 단위로 일어나는 일은 LOD가 바뀌어도 그대로라는 뜻이다.
문서가 직접 짚는 곳이 스킨드 메시다.

> a Skinned Mesh Renderer deforms LOD0 regardless of which LOD index Unity is
> currently using for rendering a mesh.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

멀리 있는 캐릭터가 삼각형은 적게 그려도, **스키닝 계산은 LOD0 정점 전체에 대해** 한다.
캐릭터가 많은 장면에서 스키닝 비용을 줄이려고 LOD를 건다면, Mesh LOD로는 그 목적을
이룰 수 없다.

생성 쪽에도 스킨드 메시 경고가 하나 더 있다.

> the generator does not take skin weights or blend shape deformations into account
> during the mesh simplification process. As a consequence, the LOD generator may
> remove indices that refer to vertices that are important for the intended mesh
> deformation.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

생성기는 모양만 보고 삼각형을 줄인다. 관절 주변처럼 변형에 중요한 정점이 빠질 수 있다.

### 생성이 시작되는 최소 크기

모든 메시가 LOD를 받는 것도 아니다.

> The original mesh must have at least 256 triangles for the simplification process
> to start.
>
> — Unity Manual 6000.3, *Mesh LOD generator*

삼각형이 256개보다 적은 메시는 Generate Mesh LODs를 켜도 LOD가 생기지 않는다. 생성이
멈추는 쪽 기준은 "대개 64개 언저리"라고만 적혀 있다.

> In most cases the minimum number is around 64.
>
> — Unity Manual 6000.3, *Mesh LOD generator*

삼각형 구성도 제한이 있다.

> Mesh LOD only supports meshes with triangle topology.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

## 6000.3에서는 LOD0에 머무는 경로가 더 많다

소개 페이지에는 Mesh LOD 선택을 아예 하지 않는 시스템 목록이 있다. 이 시스템으로
그리면 항상 LOD0이 나온다.

> The following systems do not support Mesh LOD selection. These systems always
> select LOD0 with the Mesh LOD feature.
>
> — Unity Manual 6000.3 / 6000.6, *Introduction to Mesh LOD*

이 목록이 버전마다 다르다. 두 페이지를 받아 같은 자리를 비교했다.

| 목록 항목 | 6000.3 | 6000.6 |
|---|---|---|
| Entities Graphics | 있음 | **없음** |
| Particle System | 있음 | 있음 |
| Visual Effect Graph | 있음 | 있음 |
| Static batching | 있음 | 있음 |
| GPU instancing | 있음 | **없음** |

내가 읽은 6000.6 페이지만 보고 6000.3 프로젝트에 Mesh LOD를 넣으면, **GPU instancing과
Entities Graphics로 그리는 오브젝트가 LOD0에 머문다는 줄을 못 보고 지나간다.** 6000.6에서
그 두 줄이 빠진 이유는 문서에 없다. 지원이 추가됐는지, 문서만 정리됐는지는 페이지만으로는
알 수 없다.

한 가지 헷갈리는 점도 적어 둔다. 6000.3에서 크로스페이드를 쓰려면 GPU Resident Drawer가
필요하다(아래 준비물). 그런데 GPU Resident Drawer 페이지는 자기가 하는 일을 이렇게
설명한다.

> The GPU Resident Drawer automatically uses the BatchRendererGroup API to draw
> GameObjects with GPU instancing, which reduces the number of draw calls and frees
> CPU processing time.
>
> — Unity Manual 6000.3, *Enable the GPU Resident Drawer in URP*

목록의 "GPU instancing"이 머티리얼의 Enable GPU Instancing 경로를 뜻하는지,
BatchRendererGroup 경로까지 포함하는지는 **문서가 구분하지 않는다.** 크로스페이드가
GPU Resident Drawer를 요구하니 BatchRendererGroup 경로는 Mesh LOD를 고른다고 보는 편이
자연스럽다. 하지만 문서가 그렇게 적은 건 아니다. 6000.3에서는 실제 장면에서 확인해야 할
항목이다.

Static batching도 두 버전 모두 목록에 있다. Player 설정에서 Static Batching이 켜져 있고
오브젝트가 Batching Static이면 그 오브젝트는 LOD0으로 그려진다.

### 직접 그리는 API는 LOD를 지정해야 한다

`Graphics.RenderMesh*` 계열로 직접 그릴 때도 자동 선택이 없다.

> The following APIs do not support automatic Mesh LOD selection and require
> explicitly specifying which LOD to draw. To specify an LOD in these methods, use
> the forceMeshLod property in the RenderParams struct.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

6000.3 목록에는 `Graphics.RenderMeshInstanced`, `Graphics.RenderMeshPrimitives`,
`Graphics.RenderMeshIndirect`가 있다. 6000.6 목록에는 `RenderMeshIndirect`가 빠져 있다.

### 6000.3에는 "어느 LOD인지 보여 주는 기능이 없다"

6000.3 페이지에만 있는 줄이 하나 더 있다.

> Unity doesn’t provide functionality to visualize which Mesh LOD index is being
> rendered.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

6000.6 페이지에서는 이 문장이 빠졌다. 대신 6000.6에는 6000.3에 없는 것이 생겼다.
크로스페이드 페이지의 "Preview LOD levels and transitions" 절, 그리고 Mesh Renderer
레퍼런스의 LOD 선택 막대(LOD별 색 상자와 카메라 아이콘)다. 6000.3판 Mesh Renderer
페이지에는 그 막대 설명이 없다.

6000.3에서 문서에 있는 확인 수단은 메시 에셋 Inspector의 LOD 슬라이더 하나다.

> In the Mesh Inspector window, use the LOD slider to select and view one of
> available LODs.
>
> — Unity Manual 6000.3, *Generate LODs on import*

이건 에셋에 어떤 LOD가 들어 있는지 보여 줄 뿐, 플레이 중 이 오브젝트가 어느 LOD로
그려지고 있는지는 보여 주지 않는다. 그래서 아래 예시에 LOD를 강제로 고정해 보는
스크립트를 넣었다.

## LOD는 화면 크기로 고른다

런타임 선택 기준은 한 줄이다.

> For meshes that have LODs, Unity selects a LOD index automatically based on the
> size of the object on the screen.
>
> — Unity Manual 6000.3, *Mesh LOD runtime quality*

조절하는 손잡이는 프로젝트 전체에 하나, 오브젝트마다 두 개다.

| 범위 | UI | 스크립트 | 하는 일 |
|---|---|---|---|
| 프로젝트 | Quality > Level of Detail > **Mesh LOD Threshold** | `QualitySettings.meshLodThreshold` (`float`) | 높이면 더 일찍 저디테일 LOD로 간다 |
| 오브젝트 | Mesh Renderer > Mesh LOD > **LOD Selection Bias** | `Renderer.meshLodSelectionBias` (`float`) | 계산된 LOD 값에 더한다 |
| 오브젝트 | Mesh Renderer > Mesh LOD > **LOD Override** / **Override Level** | `Renderer.forceMeshLod` (`short`) | 자동 선택을 끄고 LOD를 고정한다. `-1`이면 자동 |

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

Bias가 어떻게 더해지는지는 Mesh Renderer 레퍼런스에 예시까지 있다.

> Both the calculated index and the LOD Selection Bias value can be a decimal. Unity
> floors the sum of the values to calculate the LOD index. For example: if Unity
> calculated an index value of 4.3, and the bias value is 0.9, the resulting LOD
> index is 5.
>
> — Unity Manual 6000.3, *Mesh Renderer component reference*

계산된 값과 bias를 더한 뒤 내림한다. 그래서 bias가 1보다 작아도 LOD가 바뀔 수 있다.

**기본값과 범위는 세 항목 모두 문서에 없다.** UI 이름과 스크립트 프로퍼티를 짝지은 것도
설명 문장이 같아서 맞춘 것이다. 문서가 "이 UI가 이 프로퍼티"라고 적어 두지는 않았다.

카메라마다 따로 고르는지도 문서에 없다. 분할 화면처럼 카메라가 여럿이면 직접 확인해야
한다.

### LOD Group과 섞지 않는다

> Using Mesh LOD in combination with LOD Group might lead to unexpected outcomes and
> is not recommended.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

이미 LOD Group을 쓰는 프리팹에 Generate Mesh LODs를 켠 모델을 넣으면 이 경우가 된다. 둘
중 하나만 쓴다.

## 준비물: 버전과 설정

**버전.** Mesh LOD는 Unity 6.2에서 들어왔다. 6000.3 LTS에 있다.

> Introduced Mesh LOD, a Level of Detail (LOD) system that enables efficient
> rendering of LODs embedded within meshes.
>
> — Unity 6000.2.0 Release Notes, Features

**패키지.** Mesh LOD를 켜는 데 따로 설치할 패키지는 문서에 없다. 임포트 설정과
렌더러 설정만으로 동작한다. 렌더 파이프라인별 지원 표는 문서에 없다. 크로스페이드 절차는
URP 기준으로만 적혀 있다.

| 하려는 것 | 필요한 것 | 어디서 |
|---|---|---|
| LOD 생성 | Unity 6000.2 이상, 삼각형 256개 이상인 메시 | 모델 Import Settings |
| LOD 전환을 부드럽게 (크로스페이드) | URP, GPU Resident Drawer, LOD Cross Fade | URP Asset, Universal Renderer, Project Settings |
| 코드로 생성 (임포트 말고) | `UnityEditor.MeshLodUtility` | 에디터 스크립트 |

### 임포트 설정

모델(FBX 등)을 선택하고 Inspector의 **Model** 탭에서 켠다.

1. 모델 에셋을 선택한다.
2. **Model** 탭의 **Mesh LODs** 섹션에서 **Generate Mesh LODs**를 체크한다.
3. 필요하면 아래 옵션을 고른다.
4. **Apply**를 누른다.

| 옵션 | 문서 설명 |
|---|---|
| Generate Mesh LODs | "Generates mesh LODs for the asset and its child assets automatically." |
| Discard Odd Levels | "Reduces the number of generated LODs by discarding all LODs with an odd index (LOD1, LOD3, and so on)." |
| Limit LODs | "Limits the number of LODs that Unity generates." |
| Maximum Levels | "Defines the maximum number of levels to generate." |

> In the Inspector window, in the Mesh LODs section, select Generate mesh LODs.
>
> — Unity Manual 6000.3, *Generate LODs on import*

끄는 건 같은 체크를 해제하고 Apply다. 생성된 LOD 데이터는 그때 사라진다.

### 크로스페이드를 켜는 순서 (URP)

LOD가 바뀌는 순간 모양이 툭 바뀌는 게 거슬리면 크로스페이드를 켠다. Mesh LOD 쪽 조건은
두 개다.

> Mesh LOD supports the LOD cross-fade feature with the following limitations: GPU
> Resident Drawer must be enabled in a project. Mesh LOD does not support custom
> transition zones.
>
> — Unity Manual 6000.3, *Introduction to Mesh LOD*

GPU Resident Drawer를 켜는 순서는 URP 쪽 페이지에 있다.

1. **Project Settings > Graphics**의 Shader Stripping에서 **BatchRendererGroup
   Variants**를 **Keep All**로 둔다.
2. 사용 중인 URP Asset에서 **SRP Batcher**가 켜져 있는지 확인한다. 안 보이면 ⋮ 메뉴에서
   Show All Advanced Properties를 켠다.
3. 같은 URP Asset에서 **GPU Resident Drawer**를 **Instanced Drawing**으로 둔다.
4. Renderer List의 Universal Renderer를 열어 **Rendering Path**를 **Forward+**로 둔다.
5. URP Asset에서 **LOD Cross Fade**를 켠다.

> In the Universal Render Pipeline (URP) Asset, enable LOD Cross Fade.
>
> — Unity Manual 6000.3, *Make Mesh LOD transitions smooth*

Forward+가 아닌 프로젝트(Forward, Deferred)는 4번에서 렌더링 경로가 바뀐다. 조명과 다른
렌더 기능에도 영향이 가니 크로스페이드 하나 때문에 바꿀지는 따로 따져야 한다.

## 어디에 왜 쓰나

LOD Group을 쓰려면 LOD 메시를 외부 툴에서 따로 만들어야 했다. 배경 소품이 수백 개면 그게
일이다. Mesh LOD는 그 일을 **임포트 체크박스 하나**로 바꾼다. 그래서 맞는 자리는 이렇다.

- **정적인 배경 소품이 많은 장면.** 바위, 건물 외장, 소품처럼 화면 크기 차이가 큰 메시.
  삼각형 수가 줄어드는 효과가 바로 난다.
- **LOD를 만들 아티스트 시간이 없는 프로토타입.** 일단 켜 두고, 문제 있는 메시만 끄거나
  LOD Group으로 옮긴다.

### 임포트 설정을 폴더 단위로 강제하는 에디터 스크립트

에셋이 많으면 모델마다 체크박스를 누를 수 없다. `AssetPostprocessor`로 특정 폴더 아래
모델에만 Generate Mesh LODs를 켠다. 이 파일은 `Editor` 폴더 안에 둔다. `UnityEditor`
네임스페이스는 빌드에 들어가지 않기 때문이다.

쓰는 프로퍼티는 세 개다.

> `public bool generateMeshLods { get; set; }` — If true, Unity generates Mesh LOD
> levels for this mesh during import.
>
> `public int maximumMeshLod { get; set; }` — A negative value means that there is no
> limit on the number of LOD levels.
>
> `public MeshLodUtility.LodGenerationFlags meshLodGenerationFlags { get; set; }`
>
> — Unity Scripting API 6000.3, `ModelImporter`

`LodGenerationFlags`의 값은 6000.3 문서에 `DiscardOddLevels` 하나만 있다.

```csharp
// Assets/Editor/MeshLodImportRule.cs
using UnityEditor;

// 지정한 폴더 아래 모델에만 Mesh LOD 생성을 켠다.
public class MeshLodImportRule : AssetPostprocessor
{
    // 이 폴더 아래에 있는 모델만 대상으로 한다
    private const string TargetFolder = "Assets/Art/Props/";

    // 음수면 생성 단계 수에 제한이 없다 (ModelImporter.maximumMeshLod 문서)
    private const int NoLevelLimit = -1;

    // 소품은 LOD4까지만 만든다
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

        // 홀수 LOD를 버려 인덱스 버퍼 증가를 줄인다
        importer.meshLodGenerationFlags = MeshLodUtility.LodGenerationFlags.DiscardOddLevels;
    }
}
```

`PropMaxLevel`을 `NoLevelLimit`로 바꾸면 생성기가 멈출 때까지 만든다. 이미 임포트된
모델에는 저절로 적용되지 않는다. 폴더를 우클릭해 **Reimport**해야 한다.

### 플레이 중 LOD를 고정해 보는 컴포넌트

6000.3에는 지금 어느 LOD로 그리는지 보여 주는 기능이 없다(위 인용). 그래서 반대로
**LOD를 강제로 고정해 놓고** 화면을 본다. `Renderer.forceMeshLod`는 `short`이고 `-1`이
자동 선택이다. 메시에 LOD가 몇 개 있는지는 `Mesh.lodCount`(`int`)로 읽는다.

```csharp
using UnityEngine;

// 자식의 모든 렌더러를 지정한 Mesh LOD로 고정한다. -1이면 자동 선택으로 돌린다.
public class MeshLodPreview : MonoBehaviour
{
    // Renderer.forceMeshLod 문서: -1이면 기본 선택 방식을 쓴다
    private const short AutomaticSelection = -1;

    // 슬라이더 상한. 실제 적용 값은 메시마다 lodCount - 1로 자른다
    private const int SliderMaxLevel = 8;

    [Header("Preview")]
    [Tooltip("-1이면 자동 선택. 0 이상이면 그 LOD로 고정한다.")]
    [Range(AutomaticSelection, SliderMaxLevel)]
    [SerializeField] private int _forcedLevel = AutomaticSelection;

    [Tooltip("계산된 LOD 값에 더할 값. 양수면 더 거친 LOD 쪽으로 간다.")]
    [SerializeField] private float _selectionBias;

    private void OnEnable()
    {
        Apply();
    }

    private void OnDisable()
    {
        // 컴포넌트를 끄면 원래대로 자동 선택으로 돌린다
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

`mesh == null` 비교는 `?.`로 줄이지 않았다. `Mesh`와 `Renderer`는 `UnityEngine.Object`라
파괴된 객체가 C# `null`이 아닌 상태로 남을 수 있다. `?.`는 그걸 놓친다. `==` 비교는
Unity가 재정의해 둬서 잡아낸다.

### 씬에 붙이는 순서

1. 모델 Import Settings에서 Generate Mesh LODs를 켜고 Apply(또는 위 에디터 스크립트).
2. 프로젝트 창에서 메시 에셋을 선택하고, Inspector의 LOD 슬라이더로 LOD가 실제로
   생겼는지 본다. 삼각형이 256개 미만이면 여기서 LOD가 없다.
3. 확인할 오브젝트(또는 그 부모)에 `MeshLodPreview`를 붙인다.
4. 플레이하거나 Scene 뷰에서 `Forced Level`을 0, 1, 2 …로 올리며 어느 LOD부터
   모양이 깨지는지 본다.
5. 깨지는 메시는 Limit LODs/Maximum Levels로 그 앞에서 자르거나, 오브젝트의 LOD
   Selection Bias를 음수로 둬 덜 거친 쪽으로 민다.
6. 전체 경향은 Quality의 Mesh LOD Threshold로 맞춘다. 품질 레벨마다 다르게 둘 수 있다.
7. 확인이 끝나면 `MeshLodPreview`를 떼거나 끈다. 끄면 자동 선택으로 돌아간다.

### Mesh LOD냐 LOD Group이냐

| 상황 | 고를 것 | 이유 |
|---|---|---|
| LOD 메시를 따로 만들 여력이 없다 | Mesh LOD | 임포트할 때 자동 생성 |
| 멀리서 머티리얼을 싼 것으로 바꾸고 싶다 | LOD Group | Mesh LOD는 LOD별 머티리얼이 없다 |
| 스킨드 캐릭터의 스키닝 비용을 줄이고 싶다 | LOD Group | Mesh LOD는 LOD0을 변형한다 |
| LOD 사이에 전환 구간 폭을 따로 주고 싶다 | LOD Group | Mesh LOD는 custom transition zone 미지원 |
| 6000.3에서 GPU instancing, Entities Graphics로 그린다 | 장면에서 확인 후 결정 | 6000.3 문서 목록에서 LOD0 고정 |
| 메모리를 아끼고 싶다 | 둘 다 아니다 | Mesh LOD도 인덱스 버퍼가 늘어난다 |

### 쓰지 말아야 할 자리

- **이미 LOD Group이 걸린 프리팹.** 문서가 섞지 말라고 한다.
- **스키닝이 병목인 캐릭터.** 삼각형은 줄어도 변형 계산은 LOD0 그대로다.
- **Static batching으로 묶인 배경.** 두 버전 모두 LOD0으로 고정된다. 둘 중 하나를 골라야
  한다.
- **곡률이 크거나 조각이 많은 메시.** 생성기 페이지가 직접 경고한다.

> The generator might produce undesired results on meshes with a high curvature or
> meshes that consist of many disconnected pieces.
>
> — Unity Manual 6000.3, *Mesh LOD generator*

- **메모리가 빠듯한 플랫폼에서 메모리를 아끼려는 목적.** Mesh LOD는 그리는 양을 줄이는
  기능이지 메모리를 줄이는 기능이 아니다.

## 정리

- Mesh LOD는 LOD를 **원본 메시의 인덱스 버퍼에** 쌓는다. 정점 버퍼는 공유하고, 인덱스
  버퍼는 최대 100% 늘어난다.
- 그래서 정점에 걸린 비용(스키닝)과 머티리얼, 렌더러 설정은 **LOD0 그대로**다.
- 삼각형이 256개 미만인 메시는 LOD가 생기지 않는다.
- 선택은 화면 크기 기준이다. 손잡이는 Mesh LOD Threshold(프로젝트), LOD Selection
  Bias와 LOD Override(오브젝트)다. 기본값과 범위는 문서에 없다.
- **6000.3 문서는 GPU instancing과 Entities Graphics도 LOD0 고정 목록에 넣는다.** 6000.6
  페이지에서는 빠졌고, 이유는 적혀 있지 않다.
- 6000.3에는 플레이 중 LOD를 보여 주는 기능이 없다. `Renderer.forceMeshLod`로 고정해
  보는 게 가장 빠르다.
- LOD Group과 섞지 않는다. 크로스페이드는 URP에서 GPU Resident Drawer를 켜야 된다.

---

### 참고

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

일반 LOD를 찾아보다가 연관 검색으로 Unity 6000.6 매뉴얼의 *Introduction to Mesh LOD*
페이지(ko-kr 주소, 본문 영문)를 읽은 것이 계기다. 본문 인용은 6000.3판과 6000.6판을
같은 날 받아 대조한 것이다.
