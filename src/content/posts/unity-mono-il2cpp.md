---
pubDatetime: 2026-11-28T15:00:00+09:00
title: "Mono와 IL2CPP: 에디터는 늘 Mono이고, 그 Mono는 6.7 LTS가 마지막이다"
lang: ko
translationKey: unity-mono-il2cpp
featured: false
draft: false
tags:
  - Unity
  - C#
  - IL2CPP
  - 컴파일
  - 최적화
description: "스크립팅 백엔드를 Mono로 둘지 IL2CPP로 바꿀지 정해야 해서 매뉴얼을 따라가 봤다. 결정은 세 단계로 쪼개진다. 플랫폼이 먼저 정하고, 둘 다 되는 곳에서는 런타임 속도와 빌드 비용을 맞바꾸고, IL2CPP를 고르면 에디터가 여전히 Mono라서 검증이 빌드로 옮겨간다. 그리고 Unity는 6.7 LTS를 Mono 기반 마지막 릴리스로 못박았다."
---

**스크립팅 백엔드를 Mono로 둘지 IL2CPP로 바꿀지 정해야 해서 찾아본 것이다.**
흔히 듣는 답은 한 줄이다 — 개발 중에는 Mono, 출시는 IL2CPP. Mono는 JIT라
빌드가 빠르고, IL2CPP는 AOT라 실행이 빠르니까. 틀린 말은 아니고, Unity 매뉴얼도
그 방향을 그대로 적는다.

그런데 매뉴얼을 2022.3부터 6.6(6000.6)까지 따라 읽으면 그 한 줄은 결정을 너무
일찍 끝낸다. 실제로는 세 단계다.

1. **플랫폼이 먼저 정한다.** 고를 수 있는 플랫폼은 생각보다 적고, Android는
   아키텍처에 따라 갈린다.
2. **둘 다 되는 곳에서는 런타임 속도와 빌드 비용을 맞바꾼다.** 빌드 비용에는
   시간과 크기 말고 **빌드 머신**도 들어간다.
3. **IL2CPP를 고르면 검증 방식이 바뀐다.** 백엔드를 IL2CPP로 바꿔도 에디터의
   Play 모드는 Mono로 돈다. IL2CPP에서만 나는 문제는 빌드에서만 보인다.

그리고 이 선택지 자체에 기한이 있다. **Unity는 6.7 LTS를 Mono 기반 마지막
릴리스로 공지했고, 2026년 10월에 Mono 없는 Unity 7.0 알파를 냈다.**

이 글은 2022.3, 6000.0, 6000.6 세 버전의 매뉴얼과 스크립팅 API, 그리고 Unity 측
공지 두 개를 대조해서 그 순서대로 확인한다.

## 목차

## 고르기 전에: 차이는 JIT냐 AOT냐

매뉴얼의 백엔드 개요 페이지가 두 백엔드를 각각 한 문장으로 정의한다.

> Mono is a stable, mature .NET runtime that provides a managed environment for
> the just-in-time (JIT) compilation of your C# code.
>
> IL2CPP is Unity's ahead-of-time (AOT) pipeline that converts C# intermediate
> language (IL) to C++, then compiles to native code.
>
> — [Scripting back ends — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends)

C# 코드가 IL(중간 언어)로 컴파일되는 데까지는 둘이 같다. 갈리는 건 그 IL을
**언제** 기계어로 바꾸느냐다. Mono는 실행 중에 필요한 순간에 바꾸고, IL2CPP는
빌드할 때 C++로 옮긴 다음 플랫폼 컴파일러로 미리 다 바꿔 둔다. IL2CPP 소개
페이지가 그 빌드 과정을 다섯 단계로 적는다.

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
> — [Introduction to IL2CPP — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/il2cpp-introduction)

이 다섯 단계가 뒤의 모든 비용과 제약의 출처다. 3·4단계가 빌드 시간과 빌드
머신을 정하고, "빌드 때 미리 다 바꿔 둔다"는 점이 리플렉션과 제네릭의 제약을
만든다.

## 첫 번째 결정은 플랫폼이 한다

어떤 플랫폼에서 무엇을 고를 수 있는지는 6.6 매뉴얼의 백엔드 소개 페이지에
목록으로 있다.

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
> — [Introduction to scripting back ends — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/intro)

정리하면 이렇다.

| 플랫폼                           | 고를 수 있는 것 | 기본값 |
| -------------------------------- | --------------- | ------ |
| Windows / macOS / Linux 데스크톱 | Mono, IL2CPP    | Mono   |
| Android (Armv7)                  | Mono, IL2CPP    | Mono   |
| Android (ARM64)                  | IL2CPP만        | —      |
| iOS, Web, 대부분의 콘솔          | IL2CPP만        | —      |

**실제로 고민할 수 있는 건 데스크톱뿐이다.** iOS·Web·콘솔은 고를 게 없다.
Android가 두 줄인 이유는 Player 설정 쪽에 있다. Target Architectures 항목의 ARM64
칸에 이 주석이 달려 있다.

> **Note**: This property is enabled only when you set **Scripting Backend** to
> **IL2CPP**.
>
> — [Android Player settings — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/platform-specific/android/getting-started/class-player-settings)

**Android에서 Mono를 고르는 건 32비트 Armv7만 내보낸다는 뜻이다.** 기본값이
Mono라고 해서 Android 출시 빌드를 Mono로 둘 수 있다는 뜻은 아니다. 기본값은
"둘 다 되는 플랫폼에서 처음 열었을 때 선택된 값"일 뿐이다.

여기서 버전 사이에 문장 하나가 사라졌다. 2022.3 매뉴얼의 Mono 페이지는 반대
방향의 제약도 적어 뒀다.

> Other platforms support JIT and Mono but not ahead-of-time compilation (AOT),
> and so can't support the IL2CPP backend.
>
> — [Mono overview — Unity 2022.3 매뉴얼](https://docs.unity3d.com/2022.3/Documentation/Manual/Mono.html)

6000.0과 6000.6의 IL2CPP 소개 페이지에는 이 문장이 없고, 대신 **"IL2CPP is
supported on all platforms"**라고 적는다. 2022.3 시절의 글을 읽고 "IL2CPP를 못
쓰는 플랫폼도 있으니 Mono를 남겨 둬야 한다"고 기억하고 있다면, 지금 문서
기준으로는 그 반대다. 6.6의 소개 페이지 스스로도 버전마다 바뀐다는 단서를 단다.

> Scripting back end support can change between releases. For the latest
> information, refer to the platform-specific Player settings for your target
> platform and Unity version.
>
> — [Introduction to scripting back ends — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/intro)

## 둘 다 될 때: 런타임 속도와 빌드 비용을 맞바꾼다

데스크톱처럼 둘 다 되는 곳에서는 실제로 저울질이 필요하다. 한쪽 접시에는
런타임 성능이 올라간다. Mono 페이지가 스스로 이렇게 적는다.

> It offers fast iteration and good tooling, but has lower runtime performance
> than IL2CPP and isn't aligned with the newest .NET features.
>
> — [Mono scripting back end — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/mono)

다만 같은 페이지의 최적화 항목은 조건을 붙인다 — **"in large codebases"**.

> The JIT compilation of Mono means that it can have lower runtime performance and
> longer startup time in large codebases compared to the AOT compilation of
> IL2CPP. Always profile with Unity Profiler to spot GC and JIT hotspots.
>
> — [Mono scripting back end — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/mono)

"IL2CPP가 빠르다"는 방향은 문서가 보증한다. **얼마나 빠른지는 문서가 숫자로
주지 않는다.** 그건 프로파일러로 재라는 게 문서의 답이다. 그러니 성능 때문에
IL2CPP로 간다면, 바꾸기 전과 후를 같은 장면에서 프로파일러로 재 보는 게 결정의
근거가 된다.

GC는 저울에 올라가지 않는다. 둘이 같기 때문이다. Mono 페이지는
Boehm-Demers-Weiser 수집기를 쓴다고 적고, IL2CPP 쪽은 2026년 10월 Unity 측
답변이 **"IL2CPP will continue to use the existing Boehm GC for the foreseeable
future."**라고 적는다. 백엔드를 바꾼다고 GC 스파이크가 사라지지는 않는다.

반대쪽 접시에는 빌드 비용이 올라간다.

> However, the need to include machine code in built applications generally
> increases both the build time and the size of the final built application.
>
> — [Introduction to IL2CPP — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/il2cpp-introduction)

시간과 크기는 예상하는 대가다. 덜 알려진 건 **빌드 머신**이다. IL2CPP는 대상
플랫폼의 네이티브 도구가 필요해서 크로스 컴파일이 기본적으로 안 된다.

> This means that cross-compilation is generally not supported and to build an
> IL2CPP Player for a particular target platform you must build from an Editor
> running on the same platform. For example, to build a macOS Player with IL2CPP,
> you must build on macOS. The exception to this is Linux, where building Linux
> Players on other desktop platforms is supported.
>
> — [Introduction to IL2CPP — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/il2cpp-introduction)

Windows 한 대로 Windows·macOS·Linux 스탠드얼론을 다 뽑던 파이프라인이 Mono에서는
되고, IL2CPP에서는 macOS 빌드를 위해 Mac이 따로 필요해진다. 예외는 Linux
하나다. IL2CPP 모듈도 에디터 설치 때 따로 골라야 한다(Unity Hub에서 모듈 추가).
**데스크톱 여러 OS로 내보낸다면 이 줄이 성능 차이보다 먼저 결정을 가를 수
있다.**

빌드 시간을 줄이는 손잡이는 **IL2CPP Code Generation**이다. 여기서 이름이
바뀌었다. 2022.3 매뉴얼은 두 옵션을 **Faster runtime** / **Faster (smaller)
builds**라고 불렀고, 6000.0부터의 매뉴얼은 **Optimize for runtime speed** /
**Optimize for code size and build time**이라고 부른다. 스크립팅 API의 열거형
값은 `OptimizeSpeed` / `OptimizeSize`다.

> Il2CppCodeGeneration.OptimizeSpeed generates code that is optimized for runtime
> performance. This is the default and the behavior in previous versions of
> Unity. Il2CppCodeGeneration.OptimizeSize generates code that is optimized for
> build size and iteration. It generates less code and produces a smaller build
> but may have an impact on runtime performance, especially for generic code.
>
> — [PlayerSettings.SetIl2CppCodeGeneration — Unity 6.6 스크립팅 API](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityeditor/playersettings/setil2cppcodegeneration)

그러니 저울에는 사실 세 번째 위치가 있다. **IL2CPP + `OptimizeSize`** — IL2CPP의
제약 아래에서 돌려 보되 빌드는 덜 기다리는 자리다. 대신 같은 페이지가
**"generates a universal version of each generic type and method"**라고 적듯,
모든 제네릭이 범용 코드 경로를 탄다. 그 비용은 뒤의 제네릭 절에서 다룬다.

## IL2CPP를 고르면 검증이 빌드로 옮겨간다

여기가 한 줄짜리 답이 가장 크게 빠뜨리는 자리다. Player 설정의 Scripting
Backend는 **빌드**에 쓰는 백엔드다. 에디터의 Play 모드는 그 칸을 보지 않는다.

> The Unity Editor embeds Mono, so your C# code is managed by Mono and is subject
> to Mono's constraints when running in the Editor's Play mode.
>
> — [Mono scripting back end — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/mono)

Scripting Backend를 IL2CPP로 바꿔 놓아도 Play 버튼을 누르면 JIT로 돈다. 그러니
"개발 중에는 Mono, 출시는 IL2CPP"는 사실 **선택이 아니라 기본 상태**다. 에디터에서
매일 돌리는 게 이미 Mono이기 때문이다. IL2CPP를 고른다는 결정의 실제 내용은
**IL2CPP에서만 나는 문제를 빌드로 잡겠다**는 약속이다. 그 문제가 무엇인지는
매뉴얼의 IL2CPP limitations 페이지에 모여 있다.

| 항목                               | IL2CPP에서 어떻게 되나                                      | 문서 표현                                                                                     |
| ---------------------------------- | ----------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `System.Reflection.Emit`           | 쓸 수 없다                                                  | "An AOT platform can't implement any of the methods in the System.Reflection.Emit namespace." |
| `dynamic` 키워드                   | 지원 안 함                                                  | "This keyword requires JIT compilation, which is not possible with IL2CPP."                   |
| `System.Diagnostics.Process`       | 지원 안 함                                                  | "`System.Diagnostics.Process` API methods."                                                   |
| `MarshalAs`/`FieldOffset` 리플렉션 | 런타임 리플렉션 안 됨                                       | "It does support these attributes at compile time."                                           |
| 리플렉션 일반                      | **된다.** 단, 리플렉션으로만 쓰인 코드는 스트리핑될 수 있다 | "Unity supports reflection on AOT platforms."                                                 |
| 예외 필터(`when`)                  | 된다. 단, 실행 순서가 다르다                                | "IL2CPP uses C++ exceptions to implement managed exceptions."                                 |

리플렉션 줄은 따로 짚어 둘 만하다. "IL2CPP에서는 리플렉션이 안 된다"는 말을 자주
보는데, **문서는 된다고 적는다.** 안 되는 건 `Reflection.Emit`처럼 런타임에
코드를 새로 만드는 쪽이고, 일반 리플렉션은 대상 코드가 빌드에 남아 있으면 된다.
남아 있지 않은 경우가 문제인데, 그건 앞의 빌드 과정 2단계, 스트리핑 이야기다.

> Unity supports reflection on AOT platforms. However, if the compiler can't infer
> that the code is used via reflection, the code might not exist at runtime.
>
> — [IL2CPP limitations — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/scripting-restrictions)

예외 필터 줄은 잘 알려지지 않은 쪽이다. 필터 안에서 필드에 값을 쓰면, 그 쓰기가
**언제** 일어나는지가 Mono와 IL2CPP에서 다르다.

> On Mono the field write occurs at filter evaluation time, before entering the
> `catch` block, and in a defined order relative to other filters. On IL2CPP the
> field write might occur at a different time because the filter is simulated.
>
> — [IL2CPP limitations — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/scripting-restrictions)

에디터(Mono)에서는 정해진 순서로 돌다가 IL2CPP 빌드에서만 순서가 달라지는
버그가 여기서 나온다. 문서의 처방은 간단하다 — 필터에서 부수 효과를 빼고 상태
변경은 `catch` 안으로 옮긴다. 아래 예제에 그 형태를 넣었다.

**데스크톱에서 IL2CPP를 고민하는 중이라면 이 표가 먼저 확인할 목록이다.**
`dynamic`이나 `Process`에 기대는 코드(또는 그런 서드파티 라이브러리)가 있으면
데스크톱 IL2CPP는 그 자리에서 막힌다.

## 제네릭은 빌드 때 본 것만 빠르다

AOT라는 말의 무게가 가장 크게 실리는 곳이 제네릭이다. JIT는 `List<MyStruct>`가
처음 쓰이는 순간에 그 코드를 만들면 되지만, AOT는 빌드할 때 어떤 인스턴스가
쓰일지 알아야 한다.

> For generic types and methods, the compiler must determine which generic
> instances are used because different generic instances might require different
> code. For example, the code for `List<int>` is different than the code for
> `List<double>`. However, IL2CPP shares code for usages of reference types, so
> the same code is used for `List<object>` and `List<string>`.
>
> — [IL2CPP limitations — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/scripting-restrictions)

빌드 때 보이지 않은 인스턴스 — `MakeGenericType`으로 런타임에 만든 타입,
추론할 수 없는 제네릭 가상 메서드 호출 같은 것 — 도 **동작은 한다.** IL2CPP가
어떤 타입 인자에도 돌아가는 범용 코드를 만들어 두기 때문이다. 대신 느리다.

> To support those cases, IL2CPP generates generic code that works with any type
> parameter. However, this code is slower because it can't determine a type's
> size, or whether it's a reference or value type.
>
> — [IL2CPP limitations — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/scripting-restrictions)

이게 앞 절 `OptimizeSize`의 비용과 같은 경로다. `OptimizeSize`는 **모든**
제네릭을 이 범용 코드로 만든다. 성능 때문에 IL2CPP를 골랐는데 빌드 시간 때문에
`OptimizeSize`를 켜 두면, 제네릭이 많은 코드에서는 얻으려던 걸 일부 돌려주게
된다.

문서가 주는 대응은 세 가지다. 타입 인자가 늘 참조 형식이면 `where T : class`를
붙인다(참조 형식 공유로 떨어져서 **"no performance degradation"**). 늘 값
형식이면 `where T : struct`를 붙인다(일부 최적화는 되지만 여전히 느리다). 그리고
특정 인스턴스를 확실히 생성시키고 싶으면 호출되지 않는 메서드
`UsedOnlyForAOTCodeGeneration` 안에서 그 타입을 한 번 언급해 둔다. 이 마지막
방법도 아래 예제에 있다.

## 6.7 LTS 이후에는 선택지가 바뀐다

여기까지가 Unity 6.x 문서의 이야기다. 그런데 이 선택지 자체가 오래 가지 않는다.
Unity 측 공지(Unity Discussions의 Official 게시물)가 Mono의 끝을 적었다.

> Unity 6.7 LTS serves as our final release built upon Mono
>
> When we cross the threshold into Unity 7.0, Mono is completely stripped from
> the ecosystem.
>
> — [CoreCLR, Scripting, and Serialization Update - June 2026 — Unity Discussions](https://discussions.unity.com/t/coreclr-scripting-and-serialization-update-june-2026/1723299) (2026-06-16)

2026년 10월 5일 공지에서 Unity 7.0 첫 알파가 나왔고, Mono 없는 에디터가 실제로
나왔다.

> First off, the first alpha release of Unity 7.0 is available today!
>
> — [CoreCLR, Scripting, and .NET Update, October 2026 — Unity Discussions](https://discussions.unity.com/t/coreclr-scripting-and-net-update-october-2026/1738338) (2026-10-05)

같은 공지가 이 알파는 **"we do not recommend this for production use"**라고 하고,
아직 C# 9와 .NET Standard 2.1을 대상으로 한다고 적는다. .NET 10과 C# 14를 대상으로
하는 7.0의 날짜는 **"We cannot commit to a public date yet"**이다.

**IL2CPP는 남는다.** 같은 공지가 **"all platforms are being migrated to an
updated IL2CPP"**라고 적는다. 그러니 7.0 이후의 질문은 "Mono냐 IL2CPP냐"가 아니라
"CoreCLR이냐 IL2CPP냐"가 된다. 지금 고르는 입장에서 이 말의 뜻은 이렇다 — **6.x에서
Mono를 고르는 건 6.7 LTS까지 유효한 선택이고, IL2CPP를 고르는 건 그 뒤로도
이어지는 선택이다.**

6.6 매뉴얼에는 이미 그 준비가 들어와 있다. Enter Play Mode 설정 페이지가
기본값을 이렇게 적는다.

> By default Unity doesn't reload the scripting domain to reset the application
> state on entering Play mode, but you can configure it to do so.
>
> It's recommended to leave domain reload off to improve development iteration
> speed and prepare for Unity's adoption of the CoreCLR runtime, which doesn't
> have the domain reload concept.
>
> — [Configurable Enter Play Mode — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/code-reload-serialization/code-reload/code-reloading-editor/configurable-enter-play-mode)

6000.0의 Mono 페이지는 아직 Play 모드 진입이 도메인 리로드를 일으킨다는 쪽으로
적혀 있다. **어느 버전에서 기본값이 바뀌었는지는 문서가 적지 않는다.** 확인한
것은 6000.6 문서가 "기본값은 끔"이라고 적는다는 데까지다. `static` 필드를 Play
모드마다 초기화된다고 믿는 코드는 6.6에서 이미 깨질 수 있고, CoreCLR에서는 그
개념 자체가 없다.

## 어디에 왜 쓰나

결정의 세 단계를 코드로 옮기면 세 가지가 필요하다. 백엔드를 상황별로 바꾸는
스위치, 지금 무엇으로 돌고 있는지 확인하는 표시, 그리고 IL2CPP에서만 나는
함정을 피하는 코드 형태다.

### 동작하는 예제

첫째는 에디터 메뉴 하나로 스탠드얼론 백엔드와 Code Generation을 바꾸는
스크립트다. 저울의 세 위치 — Mono, IL2CPP 속도 우선, IL2CPP 빌드 시간 우선 — 를
그대로 메뉴로 만들었다. `SetScriptingBackend`의 `BuildTargetGroup` 오버로드는
Deprecated라서 `NamedBuildTarget` 오버로드를 쓴다.

```csharp
// Assets/Editor/ScriptingBackendMenu.cs
using UnityEditor;
using UnityEditor.Build;
using UnityEngine;

public static class ScriptingBackendMenu
{
    private const string MenuRoot = "Tools/Scripting Backend/";

    // 빠른 반복용: JIT, 빌드가 짧다. 크로스 빌드도 된다.
    [MenuItem(MenuRoot + "Standalone - Mono")]
    private static void UseMono()
    {
        PlayerSettings.SetScriptingBackend(
            NamedBuildTarget.Standalone, ScriptingImplementation.Mono2x);
        Debug.Log("Standalone 백엔드: Mono");
    }

    // 출시 빌드용: AOT, 런타임 속도 우선(기본값).
    [MenuItem(MenuRoot + "Standalone - IL2CPP (runtime speed)")]
    private static void UseIl2CppForRelease()
    {
        SetIl2Cpp(Il2CppCodeGeneration.OptimizeSpeed);
    }

    // IL2CPP 제약 아래에서 자주 확인할 때: 빌드 시간과 크기 우선.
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
        Debug.Log($"Standalone 백엔드: IL2CPP ({codeGeneration})");
    }
}
```

둘째는 지금 어떤 백엔드로 돌고 있는지 로그로 남기는 컴포넌트다. 에디터에서는
설정과 무관하게 Mono라는 걸 눈으로 확인할 수 있다. `ENABLE_MONO`와
`ENABLE_IL2CPP`는 매뉴얼의 스크립팅 심볼 표에 **"Scripting back end #define"**으로
올라 있다.

```csharp
// Assets/Scripts/ScriptingBackendReporter.cs
using UnityEngine;

public sealed class ScriptingBackendReporter : MonoBehaviour
{
#if UNITY_EDITOR
    // 에디터 Play 모드는 Player 설정과 상관없이 Mono로 돈다.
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

셋째는 앞의 두 함정 — 예외 필터의 부수 효과와 빌드 때 보이지 않는 제네릭
인스턴스 — 을 피하는 형태다. 이 클래스는 `UnityEngine.Object`가 아닌 일반 C#
클래스라서 `?.`를 써도 된다. `MonoBehaviour`나 `ScriptableObject` 같은
`UnityEngine.Object`에는 `?.` 대신 `if (obj != null)`로 확인한다.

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
        // 피할 것: when ((_lastErrorCode = e.HResult) != 0)
        // 필터 안에서 필드를 쓰면 IL2CPP에서 쓰기 시점이 달라질 수 있다.
        catch (IOException e) when (e.HResult != NoError)
        {
            // 상태 변경은 catch 안에서 한다.
            _lastErrorCode = e.HResult;
            onError?.Invoke(e.Message); // Action은 일반 C# 객체라 ?. 가능
            return null;
        }
    }

    // 참조 형식만 받는다고 못박으면 IL2CPP가 참조 형식 공유 코드로 처리한다.
    public static T FirstOrNull<T>(IReadOnlyList<T> items) where T : class
    {
        return items.Count > 0 ? items[0] : null;
    }

    // 호출하지 않는다. IL2CPP가 Dictionary<int, SaveSlot>의 특수화 코드를
    // 빌드에 넣도록 타입을 한 번 언급해 두는 자리다.
    public void UsedOnlyForAOTCodeGeneration()
    {
        new Dictionary<int, SaveSlot>();

        throw new InvalidOperationException(
            "This method is used for AOT code generation only. " +
            "Do not call it at runtime.");
    }
}
```

`UsedOnlyForAOTCodeGeneration`은 문서 예제의 이름과 구조를 그대로 따랐다. 위
예제의 `Dictionary<int, SaveSlot>`은 필드 초기화에서 이미 직접 쓰이니 컴파일 때
보이는 인스턴스이고, 이 메서드가 없어도 된다. 이 메서드가 필요한 건 그 타입이
**리플렉션이나 `MakeGenericType`으로만** 만들어질 때다. 형태를 보이려고 넣었다.

### 무엇을 고르나

결정의 세 단계를 한 표로 옮기면 이렇다. 위에서부터 읽고, 처음 걸리는 줄에서
멈춘다.

| 상황                                          | 고를 것                 | 이유                                                |
| --------------------------------------------- | ----------------------- | --------------------------------------------------- |
| iOS, Web, 콘솔                                | IL2CPP                  | 선택지가 그것뿐이다                                 |
| Android 출시                                  | IL2CPP                  | ARM64 칸이 IL2CPP에서만 켜진다                      |
| 데스크톱, `dynamic`·`Process`가 꼭 필요       | Mono                    | 문서가 "use the Mono scripting back end"라고 적는다 |
| 데스크톱, 여러 OS를 빌드 머신 한 대로 내보냄  | Mono                    | IL2CPP는 같은 OS에서 빌드해야 한다(Linux 예외)      |
| 데스크톱 출시, 런타임 성능이 중요             | IL2CPP                  | 문서가 런타임 성능과 시작 시간 이점을 적는다        |
| IL2CPP로 정했고, 빌드를 자주 돌려 확인해야 함 | IL2CPP + `OptimizeSize` | 빌드 시간과 크기를 줄인다. 출시 전 되돌린다         |
| 그 외의 데스크톱 개발 빌드                    | Mono                    | 빌드가 짧다. 기본값이기도 하다                      |

`dynamic`/`Process` 줄은 IL2CPP limitations 페이지의 마지막 문장 그대로다.

> For cases where these are required on desktop platforms, use the Mono scripting
> back end.
>
> — [IL2CPP limitations — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/scripting-restrictions)

다만 Mono를 고르는 줄은 모두 **6.7 LTS까지만 유효한 답이다.** 7.0에서 Mono가
빠지면 같은 요구에 대한 데스크톱 답은 CoreCLR 쪽으로 넘어간다. 그 CoreCLR
데스크톱 플레이어가 무엇을 지원하는지는 아직 정식 문서가 없다. 7.0 이후로 갈
프로젝트라면 지금 IL2CPP 빌드를 한 번 돌려 위 제약 표에 걸리는 게 없는지 확인해
두는 것이 어느 쪽으로 가든 손해 없는 준비다.

### 쓰지 말아야 할 자리

- **에디터에서 통과했다는 걸 IL2CPP 검증으로 쓰지 않는다.** 에디터는 Mono다.
  리플렉션·스트리핑·예외 필터·제네릭 문제는 IL2CPP 빌드에서만 드러난다.
- **출시 빌드에 `OptimizeSize`를 습관처럼 두지 않는다.** 모든 제네릭이 느린
  범용 경로를 탄다. 반복용이라면 출시 전에 `OptimizeSpeed`로 되돌린다.
- **Android 출시 빌드를 기본값(Mono)으로 두지 않는다.** ARM64를 내보낼 수 없다.
- **IL2CPP 맥 빌드를 Windows 빌드 머신에 맡기지 않는다.** 같은 OS의 에디터가
  필요하다. Linux만 예외다.
- **"빠르다더라"만으로 바꾸지 않는다.** 문서는 차이의 크기를 숫자로 주지 않는다.
  같은 장면을 두 백엔드로 프로파일링해서 판단한다.
- **새 코드에서 도메인 리로드에 기대지 않는다.** 6.6 문서의 기본값은 이미
  리로드 끔이고, CoreCLR에는 그 개념이 없다. `static` 상태는 Play 모드 진입
  시점에 코드가 직접 초기화해야 한다.

## 정리

- **차이는 JIT 대 AOT다.** 빌드 과정의 3·4단계(C++ 변환과 네이티브 컴파일)가
  IL2CPP의 비용과 제약을 모두 만든다.
- **첫 결정은 플랫폼이 한다.** 고를 수 있는 건 데스크톱과 Android Armv7뿐이고,
  거기서 기본값은 Mono다. Android ARM64는 IL2CPP에서만 켜진다. 2022.3 문서의
  "IL2CPP를 못 쓰는 플랫폼" 문장은 6000.x 문서에서 "IL2CPP is supported on all
  platforms"로 바뀌었다.
- **둘 다 되는 곳에서는 런타임 속도와 빌드 비용을 맞바꾼다.** 문서는 IL2CPP가
  빠르다고 적지만 얼마나 빠른지는 주지 않는다. 빌드 비용에는 시간·크기와 함께
  **같은 OS 빌드 머신**이 들어간다. GC는 둘이 같다.
- **IL2CPP를 고르면 검증이 빌드로 옮겨간다.** 에디터는 설정과 상관없이 Mono다.
  `Reflection.Emit`, `dynamic`, 예외 필터 순서, 빌드 때 보이지 않은 제네릭은
  빌드에서만 보인다. 리플렉션 자체는 IL2CPP에서도 된다.
- **Code Generation 옵션은 이름이 바뀌었다.** 2022.3의 Faster runtime / Faster
  (smaller) builds가 지금은 Optimize for runtime speed / Optimize for code size
  and build time이다.
- **Mono는 Unity 6.7 LTS가 마지막이다.** 7.0 알파는 Mono 없는 CoreCLR
  에디터이고, IL2CPP는 갱신된 형태로 남는다. 7.0 정식의 날짜는 아직 없다.

---

### 참고

- [Scripting back ends — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends)
- [Introduction to scripting back ends — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/intro)
- [Mono scripting back end — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/mono)
- [Mono scripting back end — Unity 6.0 매뉴얼](https://docs.unity.com/en-us/engine/6000.0/manual/programming-environment/scripting-backends/mono)
- [Mono overview — Unity 2022.3 매뉴얼](https://docs.unity3d.com/2022.3/Documentation/Manual/Mono.html)
- [Introduction to IL2CPP — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/il2cpp-introduction)
- [Introduction to IL2CPP — Unity 6.0 매뉴얼](https://docs.unity.com/en-us/engine/6000.0/manual/programming-environment/scripting-backends/il2cpp/il2cpp-introduction)
- [IL2CPP — Unity 2022.3 매뉴얼](https://docs.unity3d.com/2022.3/Documentation/Manual/IL2CPP.html)
- [IL2CPP limitations — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/scripting-backends/il2cpp/scripting-restrictions)
- [Android Player settings — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/platform-specific/android/getting-started/class-player-settings)
- [Configurable Enter Play Mode — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/code-reload-serialization/code-reload/code-reloading-editor/configurable-enter-play-mode)
- [Unity scripting symbol reference — Unity 6.6 매뉴얼](https://docs.unity.com/en-us/engine/6000.6/manual/programming-environment/script-compilation/conditional-compilation/scripting-symbol-reference)
- [PlayerSettings.SetScriptingBackend — Unity 6.6 스크립팅 API](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityeditor/playersettings/setscriptingbackend)
- [ScriptingImplementation — Unity 6.6 스크립팅 API](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityeditor/scriptingimplementation)
- [PlayerSettings.SetIl2CppCodeGeneration — Unity 6.6 스크립팅 API](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityeditor/playersettings/setil2cppcodegeneration)
- [Il2CppCodeGeneration — Unity 6.6 스크립팅 API](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityeditor/build/il2cppcodegeneration)
- [CoreCLR, Scripting, and Serialization Update - June 2026 — Unity Discussions](https://discussions.unity.com/t/coreclr-scripting-and-serialization-update-june-2026/1723299)
- [CoreCLR, Scripting, and .NET Update, October 2026 — Unity Discussions](https://discussions.unity.com/t/coreclr-scripting-and-net-update-october-2026/1738338)

이 글은 저장해 둔 클리핑이 아니라 **스크립팅 백엔드를 정해야 하는 상황에서
출발했다.** 그래서 바로잡을 원문 대신, 그 자리에서 흔히 듣는 한 줄 — "개발은
Mono, 출시는 IL2CPP" — 을 Unity 2022.3, 6000.0, 6000.6 매뉴얼과 2026년 6월·10월
Unity 공지에 대어 보고, 그 한 줄을 결정의 세 단계와 기한 하나로 풀었다. 관리 코드
스트리핑 수준은
[Unite Seoul 2025 최적화 글](/posts/unite-seoul-2025-optimization/)에서,
`link.xml`·`[Preserve]`는
[Newtonsoft Json 설치 글](/posts/unity-newtonsoft-json-install/)에서 더 다뤘다.
