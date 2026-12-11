# Defold engine compatibility

## Defold 1.14.2 stable — 2026-12-10

공식 엔진은 `1.14.2`, SHA는 `91910c486f53ff3d7bf87d3877c3f4946a5ec894`이다.
Bob release asset의 SHA-256은
`3537ed2c2516d2bee7e2f4287a0163775bb85f600aca0418e069dbf36cdc9b53`이다.
공용 Lua API 및 `defold_helper` 코드는 변경하지 않았다. 호환 tag는 `defold-1.14.2`이다.

공식 근거:

- [Stable release와 engine SHA](https://github.com/defold/defold/releases/tag/1.14.2) (metadata만 있음)
- [1.14.2 변경 이력](https://forum.defold.com/t/defold-1-14-2-has-been-released/83657)
- [1.14.1...1.14.2 commit 비교](https://github.com/defold/defold/compare/1.14.1...1.14.2)
- [공식 문서 인덱스](https://defold.com/llms.txt)

영향 판단: 변경은 Box2D v3 3.2.0·physics 이벤트, Lua JSON 구현 교체, GUI text blend mode 수정,
`window.get_display_density`, render target 보존, 벡터 폰트 path minification·교체 crash 수정,
그래픽 어댑터(DX12/Vulkan/WebGPU) 변경이 중심이다. helper는 json·physics·window·render target을
사용하지 않고 `localized_text.lua`의 `font.prewarm_text`/`gui.get_font_resource` 경로만 폰트와 닿는다.
공개 API 변경이 없어 helper 수정은 불필요하다.

검증 결과:

- `lua tests/run_lua_tests.lua`: `OK`
- `python3 -m unittest discover -s tests -p 'test_*.py'`: 15개 테스트 통과 (`OK`)
- `python3 scripts/test_engine_compatibility.py --bob .local/engine/1.14.2/bob.jar --engine-version 1.14.2 --engine-sha 91910c486f53ff3d7bf87d3877c3f4946a5ec894`: macOS headless 엔진 smoke 통과 (`DEFOLD_HELPER_ENGINE_SMOKE_OK 1.14.2 91910c486f53ff3d7bf87d3877c3f4946a5ec894`)

미검증 범위: 공식 글 대신 forum 변경 이력과 commit 목록으로 판단했다. headless 통과는 소비 게임의
플레이·광고·화면·실기기 검증이 아니며, mock·정적 폰트 검사와 실제 동적 벡터 폰트 렌더링도 구분한다.
Box2D v3 변경은 helper와 무관하나 물리를 쓰는 소비 게임의 동작은 확인하지 않았다.

2026-12-11에 소비 프로젝트의 `game.project`와 `scripts/ensure_defold.sh`를 다시 읽었다.
엔진 값은 빌드 스크립트 기본값이며, 각 게임의 이번 빌드·실행 결과가 아니다. 소비 게임은 수정하지 않았다.

| 소비 프로젝트 | 엔진 기본값 | 현재 helper dependency commit |
| --- | --- | --- |
| Blocktris | `1.14.0` | `e484c693c00890bf8eb0497b0845e15a28e573e1` |
| FirstDonut | `1.14.0` | `1c4e96da9aa941d6d88a494178ab5b300d4750e2` |
| Mini Survivor | `1.14.0` | `203e7de408151487e294aeb4aac660416f0ac11d` |
| Daily Arcade Rotation | `1.14.0` | `1c4e96da9aa941d6d88a494178ab5b300d4750e2` |
| Stack Rush (`daily-arcade-rotation/apps/stack-rush`) | `1.14.0` | `1c4e96da9aa941d6d88a494178ab5b300d4750e2` |

## Defold 1.14.1 stable — 2026-11-13

공식 엔진은 `1.14.1`, SHA는 `ee283d4dad9fa451dd6399d83602e1dc25133681`이다.
Bob release asset의 SHA-256은
`f47e0d21fee84c3c1f56adfe5feb1c328f83df9e4fe26f2616a5392b9b710b45`이다.
공용 Lua API 및 `defold_helper` 코드는 변경하지 않았다. 호환 tag는 `defold-1.14.1`이다.

공식 근거:

- [Stable release와 engine SHA](https://github.com/defold/defold/releases/tag/1.14.1)
- [1.14.1 공식 릴리즈 글](https://defold.com/2026/11/10/Defold-1-14-1/)
- [전체 변경 이력과 migration 항목](https://forum.defold.com/t/defold-1-14-1-has-been-released/83487)
- [공식 문서 인덱스](https://defold.com/llms.txt)

검증 결과:

- `lua tests/run_lua_tests.lua`: `OK`
- `python3 -m unittest discover -s tests -p 'test_*.py'`: 15개 테스트 통과 (`OK`)
- `python3 scripts/test_engine_compatibility.py --bob .local/engine/1.14.1/bob.jar --engine-version 1.14.1 --engine-sha ee283d4dad9fa451dd6399d83602e1dc25133681`: macOS headless 엔진 smoke 통과 (`DEFOLD_HELPER_ENGINE_SMOKE_OK 1.14.1 ee283d4dad9fa451dd6399d83602e1dc25133681`)

소비 프로젝트 영향 및 미검증 범위:

- 1.14.1의 주요 변경(Runtime Vector Fonts/Emoji, Native Lua DAP, glTF/PBR, OpenGL ES 2.0/WebGL 1 opt-in 및 `Exclude GLES 2.0` 기본값 활성화, attachment 없는 render target 거부)은 `defold_helper` Lua 모듈에 직접적인 breaking change를 주지 않는다.
- 레거시 WebGL 1/GLES 2.0 타겟이나 커스텀 render target을 사용하는 소비 게임은 프로젝트 설정 점검이 필요하며, 이번 작업에서는 소비 게임을 수정·빌드·배포하지 않았다.
- Headless 검사는 소비 게임의 플레이·광고·화면 렌더링·실기기 QA를 증명하지 않는다.

`localized_text.lua`는 `font.prewarm_text`와 fallback font 추가를 사용하므로 폰트 변경 검토 대상이다.
기존 Lua suite는 준비 콜백·fallback 순서·정적 폰트 분기를 mock으로 검사하며, 엔진 smoke는
`runtime=false`인 기본 폰트로 실제 GUI 설정·텍스트·입력을 검사한다. 이번 통과는 새 Vector/Emoji
글리프의 실제 렌더링과 소비 게임별 동적 폰트 품질까지 검증했다는 뜻이 아니다.
helper에는 custom render target 생성이나 native web server handler 구현이 없다.

2026-11-13에 소비 프로젝트의 `game.project`와 `scripts/ensure_defold.sh`를 다시 읽었다.
아래 엔진 값은 빌드 스크립트 기본값이며, 각 게임의 이번 빌드·실행 결과가 아니다.

| 소비 프로젝트 | 엔진 기본값 | 현재 helper dependency commit |
| --- | --- | --- |
| Blocktris | `1.14.0` | `c4c1ddbd1f0119ff544db116c788e803e2e2ba6e` |
| FirstDonut | `1.14.0` | `1c4e96da9aa941d6d88a494178ab5b300d4750e2` |
| Mini Survivor | `1.14.0` | `1c4e96da9aa941d6d88a494178ab5b300d4750e2` |
| Daily Arcade Rotation | `1.14.0` | `1c4e96da9aa941d6d88a494178ab5b300d4750e2` |
| Stack Rush (`daily-arcade-rotation/apps/stack-rush`) | `1.14.0` | `1c4e96da9aa941d6d88a494178ab5b300d4750e2` |

검색에 함께 나온 `blocktris-release`와 `mini-survivor-release`는 별도 출시 checkout으로
계산하며 dependency를 변경하지 않았다. 이 자동화는 소비 게임의 엔진·helper pin을 바꾸지 않는다.

## Defold 1.14.0 stable — 2026-10-30

공식 엔진은 `1.14.0`, SHA는 `d295ed4edff2e49072719835713e625f409849f1`이다.
Bob release asset의 SHA-256은
`d8cbe667757ca1c5f4dfd251bc98660c35e7a65ac84bf0207ccef7607de6d1a1`이다.
공용 Lua API는 변경하지 않았다. 호환 tag는 `defold-1.14.0`이며 toolkit의 API 버전 `0.6.0`과 구분한다.

공식 근거:

- [Stable release와 engine SHA](https://github.com/defold/defold/releases/tag/1.14.0)
- [기능과 breaking changes](https://defold.com/2026/10/12/Defold-1-14-0/)
- [공식 문서 인덱스](https://defold.com/llms.txt)

## 검증과 재현

macOS에서 Java와 Lua를 준비하고 공식 Bob을 ignored 경로에 설치한다.

```sh
mkdir -p .local/engine/1.14.0
curl -fL https://github.com/defold/defold/releases/download/1.14.0/bob.jar \
  -o .local/engine/1.14.0/bob.jar
printf '%s  %s\n' \
  d8cbe667757ca1c5f4dfd251bc98660c35e7a65ac84bf0207ccef7607de6d1a1 \
  .local/engine/1.14.0/bob.jar | shasum -a 256 -c -
lua tests/run_lua_tests.lua
python3 -m unittest discover -s tests -p 'test_*.py'
python3 scripts/test_engine_compatibility.py
```

2026-10-30에 Lua 17개 suite, Python 9개 test와 macOS headless 실제 엔진 smoke가 통과했다.
엔진 smoke는 15개 helper 모듈을 컴파일·로드하고 실제 `gui`, `vmath`, `sys.save/load`를 호출한다.
설정 패널의 press/release hit test, 음소거 설정 저장·재조회, 닫기와 점수 저장·재조회를 검사한다.
저장은 전용 `defold-helper-engine-smoke` namespace만 사용하고 생성한 파일은 제거한다.
각 실행의 project, bundle, runtime log는 `.local/engine-smoke-*`에 보존한다.
성공은 프로세스 exit 0과 `DEFOLD_HELPER_ENGINE_SMOKE_OK 1.14.0 <engine-sha>`가 함께 있어야 한다.

Headless 검사는 화면 렌더링 품질이나 소비 게임의 플레이·광고·실기기 QA를 증명하지 않는다.
Android/iOS/macOS graphics backend의 실기기 검증과 스토어 제출·공개는 이 호환 tag의 검증 범위가 아니다.

## Inventory와 승인된 적용 범위

2026-10-30 works inventory에서 `game.project` 16개를 발견했다. 그중 helper 소비자는 아래 5개이다.
엔진 알림의 이전 버전 `1.13.2`는 release monitor 기준이며 로컬 프로젝트 버전과 다르다.

| 소비 프로젝트 | 기존 Bob 출처 | 기존 helper commit |
| --- | --- | --- |
| Blocktris | FirstDonut 공유 Bob 1.13.1 | `14103257e5e70d26aa01b8fbfa3073c0f22f1216` |
| FirstDonut | project Bob 1.13.1 | `14103257e5e70d26aa01b8fbfa3073c0f22f1216` |
| Mini Survivor | project Bob 1.13.0 | `68597b3aef0a9c2538edd9e9168deb5f32416f76` |
| Daily Arcade Rotation | FirstDonut 공유 Bob 1.13.1 | `d5459865e236ba615ad013fd8dcfaac75620260d` |
| Stack Rush (`daily-arcade-rotation/apps/stack-rush`) | product builder의 FirstDonut 공유 Bob 1.13.1 | `14103257e5e70d26aa01b8fbfa3073c0f22f1216` |

사용자가 helper와 위 5개 소비 게임을 적용 대상으로 지정했다. 소비자는 호환 tag가 가리키는
immutable commit을 dependency로 사용하고 각 project의 `.local/defold/1.14.0/bob.jar`로 빌드한다.
기존 FirstDonut의 `tools/defold/bob.jar`는 다른 게임들도 참조하므로 그대로 둔다.
독립 TextRPGM 1.12.3, playground 게임과 export/검증 복사본은 이번 적용 대상이 아니다.

## Breaking change 영향

- Native ABI: helper 자체는 Lua이고 C++ handle을 보관하지 않는다. 소비자의 font app manifest와
  Android native extension은 1.14.0 SDK로 새로 빌드해야 하며 구형 엔진 binary를 재사용하면 안 된다.
- Shared Lua state: FirstDonut과 Mini Survivor는 이미 `shared_state = 1`이다.
  다른 소비자는 기본값을 사용한다. `shared_state = 0`에 의존하는 소비자는 발견되지 않았다.
- Windows x86: 소비자의 실제 Windows target을 새로 추가하지 않는다. 지원이 제거된 `x86-win32`
  font app manifest 항목은 제거하고 기존 x86_64 항목을 유지한다.
- Accelerometer: 소비자의 input binding에서 가속도 입력 사용 여부를 확인한다. 사용하지 않으면
  새 기본값을 유지한다.
- Editor resource-type API: helper는 해당 editor plugin API를 사용하지 않는다.
  이 머신에서 실행 중인 Defold Editor는 발견되지 않았으며 검증 대상은 Bob 기반 빌드다.
- Metal 기본값과 모바일 safe area: Headless 통과로 검증했다고 보지 않으며 플랫폼별 화면 QA와 구분한다.
