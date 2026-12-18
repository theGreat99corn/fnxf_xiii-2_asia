# FNXF XIII-2 for Asia Release

Nintendo Switch용 FINAL FANTASY XIII-2 정적 재컴파일(Static Recompilation)

이 저장소에는 게임 파일이 포함되어 있지 않습니다.

## Xbox 360 버전 대비 추가된 기능
첫 실행 시 설정 메뉴가 나타납니다(홈브류 실행 후 A 버튼을 연타하면 다시 표시됨). 휴대용 모드와 독(Docked) 모드의 그래픽 설정을 각각 따로 지정할 수 있습니다:
- 언어: 영어, 한국어, 중국어 번체(대만, 홍콩) 및 `/switch/fnxf_xiii-2/lang` 폴더에 있는 언어 팩(아래 설명 참조)
- 프레임 간격(Frame interval): 프레임당 1~4회 디스플레이 주사(기본값 2는 30 FPS, 1은 60 Hz에서 60 FPS)
- 3D 씬 해상도: 1024x576, 1280x720(게임 원본, 기본값), 1600x900, 1920x1080
- 동적 해상도(기본값: 설정 해상도의 최소 50%까지 축소)
- 안티에일리어싱(두 모드 공통 적용): 끄기, MSAA 2x(게임 원본, 기본값), MSAA 4x, MSAA 8x 또는 FSR 3.1
- 업스케일러(두 모드 공통 적용): Lanczos(기본값) 또는 FSR 1
- 도전 과제(업적) 목록

 추가 개선 사항:
- 도전 과제 달성 시 팝업 표시
- 1080p TV에 독 연결 시 1920x1080 출력
- 게임 인터페이스에 Switch 버튼 표시
- 사용자 및 대용량 저장 장치 선택 팝업 제거, 저장 메뉴에서 대용량 저장 장치 옵션 제거
- 추가 콘텐츠 해금을 위해 본인의 FNXF XIII 포팅 버전의 Final Fantasy XIII 세이브 파일을 정상적으로 인식
- 메인 메뉴 및 설정에서 온라인 기능과 관련된 모든 항목 제거

## 성능
Xbox 360 버전의 게임 자체가 원래 성능이 좋지 않았기 때문에, 이 릴리스가 마법처럼 성능을 개선해 주지는 않습니다. 기본 설정 및 순정 휴대용 클럭에서 프롤로그 컷신은 거의 30 FPS로 고정되어 실행되지만, 프롤로그 전투에서는 20 FPS 안팎으로 자주 떨어집니다. 이후 게임 본편에서도 프레임 드랍이 심해집니다(CPU 부하가 가장 심한 구간은 세라(Serah)와 함께 처음 밖으로 나가는 장면으로, 보이는 모든 NPC와 몬스터가 스크립트가 아닌 전체 AI와 물리 연산을 사용하기 때문에 10~20 FPS까지 떨어집니다). 따라서 추가적인 FPS 확보를 위해 CPU를 최대한 높게 오버클럭하고 RAM도 함께 오버클럭하는 것이 필수적입니다. CPU만 1963 MHz로 오버클럭해도(GPU 460 MHz, RAM 1331 MHz 유지) 게임의 99%를 30 FPS로 즐길 수 있습니다.

## 필요한 게임 파일
Title ID가 `53510806`이고 Media ID가 `0A8F2A8A`인 Xbox 360 버전과 Title Update 5(버전 0.0.5.8)가 필요합니다. 이 포팅 버전은 업데이트된 게임을 기준으로 제작되었으므로 업데이트 없이는 작동하지 않습니다.
게임 내 텍스트는 영어, 한국어, 중국어 번체를 지원합니다. 추가 언어는 아래의 언어 팩을 통해 지원됩니다.
Releases에서 NRO 파일을 다운로드했다면 "게임 데이터(Game data)" 섹션으로 건너뛰세요.

## 빌드 도구 (Windows)
```
    winget install Kitware.CMake
    winget install Ninja-build.Ninja
    winget install Python.Python.3.14
    winget install LLVM.LLVM --version 20.1.0
    winget install Microsoft.VisualStudio.BuildTools --override "--passive --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
```
Git(`winget install Git.Git`)은 `build_ppc_tests.bat` 실행 시에만 필요합니다.
devkitPro는 winget에 없습니다. 설치 파일(https://github.com/devkitPro/installer/releases, "Switch Development")로 설치한 다음, devkitPro MSYS2 셸에서 다음 명령어를 실행하세요:
    pacman -S switch-dev switch-zlib switch-zstd

Windows `PATH` 환경 변수에 `DEVKITPRO`를 devkitPro 설치 폴더 경로로 설정하세요.

## 빌드 방법
디스크에서 추출한 `default.xex`, `z0070.xex`, `z0130.xex`, `z0160.xex`, `z0161.xex` 파일과 타이틀 업데이트의 `default.xexp`, `z0070.xexp`, `z0130.xexp`, `z0160.xexp`, `z0161.xexp` 파일을 `app/assets/` 폴더에 넣습니다.
`build_switch_batched.bat`을 실행합니다. 결과물은 `out/fnxf_xiii-2` 폴더에 생성됩니다.
`fnxf_xiii-2` 폴더를 SD 카드의 `/switch` 경로에 복사합니다.

## 게임 데이터
SD 카드의 `/switch/fnxf_xiii-2/assets` 경로에 다음 파일들을 넣습니다:
디스크의 내용물을 복사합니다.
타이틀 업데이트 파일들을 복사합니다.
전체 예상 파일 구조:
```
switch
└── fnxf_xiii-2
    ├── assets
    │   ├── alba_data
    │   │   ├── img.key
    │   │   ├── movie
    │   │   │   └── moviee.x360.bin
    │   │   ├── sys
    │   │   │   ├── filelist_scre.x360.bin
    │   │   │   ├── fileliste.x360.bin
    │   │   │   ├── movieliste.x360.bin
    │   │   │   ├── white_imgdat_0.x360.bin
    │   │   │   ├── white_imgdat_1.x360.bin
    │   │   │   ├── white_imge.x360.bin
    │   │   │   └── white_scre.x360.bin
    │   │   └── zone
    │   │       ├── white_z0010e_img.x360.bin
    │   │       ├── white_z0010e_img2.x360.bin
    │   │       ├── white_z0020e_img.x360.bin
    │   │       ├── white_z0020e_img2.x360.bin
    │   │       ├── white_z0030e_img.x360.bin
    │   │       ├── white_z0030e_img2.x360.bin
    │   │       ├── white_z0043e_img.x360.bin
    │   │       ├── white_z0043e_img2.x360.bin
    │   │       ├── white_z0052e_img.x360.bin
    │   │       ├── white_z0052e_img2.x360.bin
    │   │       ├── white_z0060e_img.x360.bin
    │   │       ├── white_z0060e_img2.x360.bin
    │   │       ├── white_z0070e_img.x360.bin
    │   │       ├── white_z0070e_img2.x360.bin
    │   │       ├── white_z0080e_img.x360.bin
    │   │       ├── white_z0080e_img2.x360.bin
    │   │       ├── white_z0092e_img.x360.bin
    │   │       ├── white_z0092e_img2.x360.bin
    │   │       ├── white_z0114e_img.x360.bin
    │   │       ├── white_z0114e_img2.x360.bin
    │   │       ├── white_z0130e_img.x360.bin
    │   │       ├── white_z0130e_img2.x360.bin
    │   │       ├── white_z0157e_img.x360.bin
    │   │       ├── white_z0157e_img2.x360.bin
    │   │       ├── white_z0160e_img.x360.bin
    │   │       ├── white_z0160e_img2.x360.bin
    │   │       ├── white_z0191e_img.x360.bin
    │   │       ├── white_z0191e_img2.x360.bin
    │   │       ├── white_z0210e_img.x360.bin
    │   │       ├── white_z0210e_img2.x360.bin
    │   │       ├── white_z0220e_img.x360.bin
    │   │       ├── white_z0220e_img2.x360.bin
    │   │       ├── white_z0230e_img.x360.bin
    │   │       ├── white_z0230e_img2.x360.bin
    │   │       ├── white_z0240e_img.x360.bin
    │   │       └── white_z0240e_img2.x360.bin
    │   ├── default.xex
    │   ├── default.xexp
    │   ├── filelist_patch_e.x360.bin
    │   ├── filelist_patch_scr_e.x360.bin
    │   ├── nxeart
    │   ├── white_patch_e.x360.bin
    │   ├── white_patch_scr_e.x360.bin
    │   ├── z0070.xex
    │   ├── z0070.xexp
    │   ├── z0130.xex
    │   ├── z0130.xexp
    │   ├── z0160.xex
    │   ├── z0160.xexp
    │   ├── z0161.xex
    │   └── z0161.xexp
    ├── dlcs
    ├── fnxf_xiii-2_o3_lto.nro
    ├── lang
    └── shaders
        ├── fnxf_xiii_2_uam_paths_release.txt
        ├── fnxf_xiii_2_variants_release.txt
        └── pipeline_list_release.txt
```
모든 출시 후 콘텐츠에 접근할 수 있게 해주는 DLC 목록(필수 아님):
이름	ID
Accessory's Pack: Diva's Gift	`2AC5D30890D75E7E061987E996833C807CED7C0253`
Accessory's Pack: Famitsu Special	`646ECC0C0C033417E47DE796103B3C035C09F9A453`
Accessory's Pack: Goddess's Gospel	`C90E72910539E9611579E174AC0A65EC9E0FEFC753`
DLC Bundle Pack	`58D2695DF8A6B290B161A2CF02C0839B1873EEF353`
Noel's Outfit: Ezio Auditore	`0876C8EC6714B20EF0653968143F43F23D82A3E953`
Noel's Outfit: N7 Armor	`05CB47C2270FF7554CF06FA45FFBD9BEB967BCC953`
Serah's Weapon: Seraphic Wing	`67B4355D2786D2C25DC747074331E34A9FE7C6B653`
Serah's Outfit: Style & Steel	`964BB3DE37549CFBED10D175F281D20B1C12BB2E53`
Serah's Outfit: N7 Armor	`D9F4772A042CF18484A4DA956836CB4A341B01E353`
더 많은 DLC가 출시되었지만, 나머지 DLC는 모두 `DLC Bundle Pack`에 포함되어 있습니다. 다른 개별 DLC를 설치하면 부팅 시 충돌(크래시)이 발생합니다.
DLC 전체 파일 구조:
```
switch
└── fnxf_xiii-2
    └── dlcs
        ├── 2AC5D30890D75E7E061987E996833C807CED7C0253
            ├── identifier
            ├── filelist_p0010001img_e.x360.bin
            └── white_p0010001img_e.x360.bin
        ├── 646ECC0C0C033417E47DE796103B3C035C09F9A453
            ├── identifier
            ├── filelist_p0000028img_e.x360.bin
            └── white_p0000028img_e.x360.bin
        ├── C90E72910539E9611579E174AC0A65EC9E0FEFC753
            ├── identifier
            ├── filelist_p0010002img_e.x360.bin
            └── white_p0010002img_e.x360.bin
        ├── 58D2695DF8A6B290B161A2CF02C0839B1873EEF353
            ├── identifier
            ├── filelist_p0000071img_e.x360.bin
            ├── filelist_p0000071scr_e.x360.bin
            ├── white_p0000071img_e.x360.bin
            └── white_p0000071scr_e.x360.bin
        ├── 0876C8EC6714B20EF0653968143F43F23D82A3E953
            ├── identifier
            ├── filelist_p0000020img_e.x360.bin
            └── white_p0000020img_e.x360.bin
        ├── 05CB47C2270FF7554CF06FA45FFBD9BEB967BCC953
            ├── identifier
            ├── filelist_p0000018img_e.x360.bin
            └── white_p0000018img_e.x360.bin
        ├── 67B4355D2786D2C25DC747074331E34A9FE7C6B653
            ├── identifier
            ├── filelist_p0000021img_e.x360.bin
            └── white_p0000021img_e.x360.bin
        ├── 964BB3DE37549CFBED10D175F281D20B1C12BB2E53
            ├── identifier
            ├── filelist_p0000019img_e.x360.bin
            └── white_p0000019img_e.x360.bin
        └── D9F4772A042CF18484A4DA956836CB4A341B01E353
            ├── identifier
            ├── filelist_p0000017img_e.x360.bin
            └── white_p0000017img_e.x360.bin
```
첫 실행 시 콘솔에서 게임의 셰이더(기본 셰이더 약 19,000개 + 변형 셰이더 약 17,000개 + 중간 셰이더 약 26,000개)를 컴파일하며, 약 2시간이 소요됩니다. 첫 실행 중 게임이 실행 파일을 통해 추가 셰이더를 밀어 넣으므로, 게임 플레이 구간까지 진입한 직후 게임을 종료하고 다시 실행하는 것을 권장합니다. 그러면 추가로 400개의 셰이더가 사전 컴파일됩니다.

## 언어 팩
이 포팅 버전은 Xbox 360 버전에 없는 언어로 게임을 표시할 수 있습니다. 언어 팩은 SD 카드의 `/switch/fnxf_xiii-2/lang` 폴더에 있는 단일 zip 파일입니다(예: `lang/pl.zip`). 해당 폴더에 있는 모든 팩은 설정 메뉴의 언어(Language) 항목에 표시됩니다. 언어 팩은 게임의 텍스트를 교체하며, 팩에 없는 텍스트는 기본 언어(base language)의 텍스트가 사용됩니다. 게임 원본 파일은 전혀 변경되지 않으며, 게임이 파일을 읽을 때 팩이 적용됩니다.

언어 팩 구성 요소(`language.ini`만 필수):

`language.ini`: 메뉴에 표시될 언어 이름(`name`), 기반이 되는 게임 언어(`base`: english, german, french, spanish 또는 italian), 제작진(`credits`), 그리고 `[port]` 섹션에 해당 언어로 번역된 포팅 자체의 텍스트(설정 메뉴, 셰이더 컴파일 화면)
`texts/`: 게임 내 텍스트
`glyphs/`: 게임 폰트에 없는 글자를 이미지로 제공(`glyphs.ini`: 각 이미지가 대체할 문자 정보, 폰트 크기별 PNG 파일)
`images/`: 게임 텍스처를 대체할 번역된 이미지(지역 이름, 튜토리얼, 타이틀 로고 등)(`images.ini`: 데이터 해시값을 기준으로 각 PNG가 대체할 텍스처 정보)
`layouts/`: 번역된 이미지가 더 많은 공간을 필요로 할 때의 인터페이스 레이아웃 변경 사항(`layouts.ini`)
`achievements.toml`: 도전 과제 팝업 및 설정 메뉴에 표시될 도전 과제 이름과 설명
`tools/` 폴더의 도구들은 게임 파일(예: WhiteBinTools로 게임 아카이브에서 추출)로부터 언어 팩의 구성 요소를 생성합니다. 여기에는 `ztr_to_texts.py`(텍스트), `font_export.py`(새 글자를 그리기 위한 폰트 글자 추출), `texture_export.py`(`images.ini` 줄과 함께 텍스처를 PNG로 추출), `lang_image_parts.py`(번역된 이미지에서 변경된 부분만 잘라내기), `layout_diff.py`(번역에 따른 레이아웃 변경 사항)가 포함됩니다. 각 도구의 사용법은 파일 상단에 적혀 있습니다. 이 도구들은 PC 버전 폴란드어 팬 번역을 기준으로 제작되었으며, 다른 팬 번역은 다른 방식을 사용했을 수 있어 이를 지원하기 위한 추가 코드가 필요할 수 있습니다.

## 포함된 언어 팩 (Upstream)
폴란드어(Polish) - CosmoFF 그룹(www.balamb.pl)의 팬 번역으로 제작되었습니다: Em 및 Robin 작업, Em, Arf, Noel, Papa Belzemond, korni 테스트, Albeoris 및 Jindrich "Kruci" Tomek(rk-translations.cz)의 기술 지원. PC(Steam) 버전 1.0.1(2023년 2월 12일)에서 변환되었습니다: 텍스트, 폰트의 폴란드어 글자, 번역된 이미지 및 레이아웃이 포함되어 있습니다. 도전 과제, 부팅 메뉴 및 셰이더 컴파일러 텍스트는 Claude가 작성했습니다. 이 팩은 번역가들의 허가를 받아 본 저장소에 포함되어 있습니다. 번역가 후원하기:<br>!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)  ![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)

## 최고 성능을 내는 방법
`build_switch_batched.bat`으로 빌드하고 콘솔에서 실행하여 셰이더 사전 컴파일을 완료합니다.
`pgo_generate_switch_batched.bat`으로 빌드하고 콘솔에서 `fnxf_xiii-2_pgo.nro`를 실행합니다.
인트로 영상을 건너뛰고 새 게임을 시작합니다. 15초 후 영상을 건너뛰고, 두 번째 대화 선택지가 나올 때까지 정상적으로 플레이(달리는 도중 나오는 영상은 건너뜀)한 뒤 게임을 종료합니다.
SD 카드의 `/switch/fnxf_xiii-2/pgo` 폴더에 있는 `run_*.fxpg` 파일들을 프로젝트 루트의 `pgo/` 폴더로 복사합니다.
`pgo_use_switch_o3_lto_batched.bat`으로 빌드합니다. 최종 NRO 파일은 `out/fnxf_xiii-2/fnxf_xiii-2_o3_lto.nro`에 생성됩니다.

## 서드파티 코드
reNut: 본 프로젝트의 기반이 된 프로젝트 및 렌더러
renut_nx_ultimate_base: 최적화 패스
ReXGlue SDK (`sdk/`는 이 프로젝트의 포크): Xenia에서 파생됨
XenosRecomp (reblue의 포크): 셰이더 변환(수정된 버전이 본 저장소에 포함됨)
plume: 렌더링 백엔드(수정된 버전이 본 저장소에 포함됨)
uam 및 Mesa의 GLSL 컴파일러: deko3d 셰이더 컴파일러(수정된 버전이 본 저장소에 포함됨)
AMD FidelityFX Super Resolution 3.1 (수정된 버전) 및 1.0
Xenia Canary의 PowerPC 명령어 테스트
FFmpeg, fmt, spdlog, toml++, inja, nlohmann/json, CLI11, SIMDe, libmspack, o1heap, xxHash, zstd, stb, utfcpp, tiny-AES-c, aes_128, smol-v, volk, Vulkan-Headers, VulkanMemoryAllocator
devkitPro의 devkitA64, libnx 및 deko3d (본 저장소에 포함되지 않음)
각 코드는 해당 폴더 내의 고유 라이선스를 따릅니다.


-----------EN-----------

Static Recompilation of FINAL FANTASY XIII-2 for Nintendo Switch

No game files are in this repository.

If you want to contribute, you can send me `fnxf_xiii_2_variants.txt`, `fnxf_xiii_2_uam_paths.txt`  `pipeline_list.txt` from `fnxf_xiii-2/shaders` folder after playing some part of game, the best would be if you would send it after finishing whole game.

## Additions over the Xbox 360 release

A settings menu at the first start (smash A button after launching homebrew to show it again), with separate graphics settings for handheld and docked:

- Language: English, Korean, Traditional Chinese (Tw, Hk) and the language packs in `/switch/fnxf_xiii-2/lang` (below)
- Frame interval: 1 to 4 display refreshes a frame (2, the default, is 30 FPS; 1 is 60 FPS at 60 Hz)
- Resolution of the 3D scene: 1024x576, 1280x720 (the game's own, the default), 1600x900, 1920x1080
- Dynamic resolution (the default: down to 50% of the resolution)
- Anti-aliasing, one choice for both modes: off, MSAA 2x (the game's own, the default), MSAA 4x, MSAA 8x or FSR 3.1
- Upscaler, one choice for both modes: Lanczos (the default) or FSR 1
- The list of achievements

Additional improvements:
- A popup when an achievement is unlocked
- 1920x1080 output when docked on a 1080p TV
- The Switch's buttons in the game's interface
- Removed the popups about selecting user and mass storage device, removed mass storage device option from save menu
- Game detects properly Final Fantasy XIII saves from my FNXF XIII port for additional content unlocked
- Removed everything related to online functionalities from main menu and settings

## Performance
Game on Xbox 360 already had bad performance, this release doesn't magically make it better. All prologue cutscenes run at almost locked 30 FPS with stock handheld clocks at default settings, but prologue battles drop to around 20 FPS pretty often. Game itself later drops FPS heavily (from which the heaviest on CPU is when we go outside first time with Serah, dropping to 10-20 FPS because all NPCs and monsters you see are not scripted, full AI and physics are used) so it's required to overclock CPU to as high as you can + RAM for extra FPS. With only CPU overclocked to 1963 MHz (so GPU stays at 460 MHz and RAM at 1331 MHz) you get 99% of game at 30 FPS.

## Required game files

The Xbox 360 release with Title ID `53510806` and Media ID `0A8F2A8A`, and its Title Update 5 (so version is 0.0.5.8): the port is made for the updated game and does not work without it.

Its texts are in English, Korean and Traditional Chinese. More languages through language packs, more below.

Skip to "Game data" section if you downloaded NRO from Releases.

## Tools (Windows)
```
    winget install Kitware.CMake
    winget install Ninja-build.Ninja
    winget install Python.Python.3.14
    winget install LLVM.LLVM --version 20.1.0
    winget install Microsoft.VisualStudio.BuildTools --override "--passive --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
```

Git (`winget install Git.Git`) is needed only by `build_ppc_tests.bat`.

devkitPro is not in winget. Install it with its installer (https://github.com/devkitPro/installer/releases,
"Switch Development"), then in the devkitPro MSYS2 shell:

    pacman -S switch-dev switch-zlib switch-zstd

Set `DEVKITPRO` to devkitPro's folder in Windows `PATH` variables.

## Building

1. Put `default.xex`, `z0070.xex`, `z0130.xex`, `z0160.xex` and `z0161.xex` from the disc, and the title update's `default.xexp`, `z0070.xexp`, `z0130.xexp`, `z0160.xexp` and `z0161.xexp`, into `app/assets/`.
2. Run `build_switch_batched.bat`. The result is the folder `out/fnxf_xiii-2`.
3. Copy `fnxf_xiii-2` to the SD card's `/switch`.

## Game data

On the SD card, into `/switch/fnxf_xiii-2/assets`:

1. Copy the contents of the disc.
2. Copy the title update's files.

Full file tree expected:
```
switch
└── fnxf_xiii-2
    ├── assets
    │   ├── alba_data
    │   │   ├── img.key
    │   │   ├── movie
    │   │   │   └── moviee.x360.bin
    │   │   ├── sys
    │   │   │   ├── filelist_scre.x360.bin
    │   │   │   ├── fileliste.x360.bin
    │   │   │   ├── movieliste.x360.bin
    │   │   │   ├── white_imgdat_0.x360.bin
    │   │   │   ├── white_imgdat_1.x360.bin
    │   │   │   ├── white_imge.x360.bin
    │   │   │   └── white_scre.x360.bin
    │   │   └── zone
    │   │       ├── white_z0010e_img.x360.bin
    │   │       ├── white_z0010e_img2.x360.bin
    │   │       ├── white_z0020e_img.x360.bin
    │   │       ├── white_z0020e_img2.x360.bin
    │   │       ├── white_z0030e_img.x360.bin
    │   │       ├── white_z0030e_img2.x360.bin
    │   │       ├── white_z0043e_img.x360.bin
    │   │       ├── white_z0043e_img2.x360.bin
    │   │       ├── white_z0052e_img.x360.bin
    │   │       ├── white_z0052e_img2.x360.bin
    │   │       ├── white_z0060e_img.x360.bin
    │   │       ├── white_z0060e_img2.x360.bin
    │   │       ├── white_z0070e_img.x360.bin
    │   │       ├── white_z0070e_img2.x360.bin
    │   │       ├── white_z0080e_img.x360.bin
    │   │       ├── white_z0080e_img2.x360.bin
    │   │       ├── white_z0092e_img.x360.bin
    │   │       ├── white_z0092e_img2.x360.bin
    │   │       ├── white_z0114e_img.x360.bin
    │   │       ├── white_z0114e_img2.x360.bin
    │   │       ├── white_z0130e_img.x360.bin
    │   │       ├── white_z0130e_img2.x360.bin
    │   │       ├── white_z0157e_img.x360.bin
    │   │       ├── white_z0157e_img2.x360.bin
    │   │       ├── white_z0160e_img.x360.bin
    │   │       ├── white_z0160e_img2.x360.bin
    │   │       ├── white_z0191e_img.x360.bin
    │   │       ├── white_z0191e_img2.x360.bin
    │   │       ├── white_z0210e_img.x360.bin
    │   │       ├── white_z0210e_img2.x360.bin
    │   │       ├── white_z0220e_img.x360.bin
    │   │       ├── white_z0220e_img2.x360.bin
    │   │       ├── white_z0230e_img.x360.bin
    │   │       ├── white_z0230e_img2.x360.bin
    │   │       ├── white_z0240e_img.x360.bin
    │   │       └── white_z0240e_img2.x360.bin
    │   ├── default.xex
    │   ├── default.xexp
    │   ├── filelist_patch_e.x360.bin
    │   ├── filelist_patch_scr_e.x360.bin
    │   ├── nxeart
    │   ├── white_patch_e.x360.bin
    │   ├── white_patch_scr_e.x360.bin
    │   ├── z0070.xex
    │   ├── z0070.xexp
    │   ├── z0130.xex
    │   ├── z0130.xexp
    │   ├── z0160.xex
    │   ├── z0160.xexp
    │   ├── z0161.xex
    │   └── z0161.xexp
    ├── dlcs
    ├── fnxf_xiii-2_o3_lto.nro
    ├── fnxf_xiii-2_o3_lto.sym
    ├── lang
    │   └── pl.zip
    └── shaders
        ├── fnxf_xiii_2_uam_paths_release.txt
        ├── fnxf_xiii_2_variants_release.txt
        └── pipeline_list_release.txt
```

List of DLCs that gives you access to whole post release content, not obligatory:
| Name | ID |
| ---- | -- |
| Accessory's Pack: Diva's Gift | `2AC5D30890D75E7E061987E996833C807CED7C0253` |
| Accessory's Pack: Famitsu Special | `646ECC0C0C033417E47DE796103B3C035C09F9A453` |
| Accessory's Pack: Goddess's Gospel | `C90E72910539E9611579E174AC0A65EC9E0FEFC753` |
| DLC Bundle Pack | `58D2695DF8A6B290B161A2CF02C0839B1873EEF353` |
| Noel's Outfit: Ezio Auditore | `0876C8EC6714B20EF0653968143F43F23D82A3E953` |
| Noel's Outfit: N7 Armor | `05CB47C2270FF7554CF06FA45FFBD9BEB967BCC953` |
| Serah's Weapon: Seraphic Wing | `67B4355D2786D2C25DC747074331E34A9FE7C6B653` |
| Serah's Outfit: Style & Steel | `964BB3DE37549CFBED10D175F281D20B1C12BB2E53` |
| Serah's Outfit: N7 Armor | `D9F4772A042CF18484A4DA956836CB4A341B01E353` |

There were more DLCs released, but all of them are inside DLC Bundle Pack. If you will install them anyway, expect crash at boot.

DLC full file tree:
```
switch
└── fnxf_xiii-2
    └── dlcs
        ├── 2AC5D30890D75E7E061987E996833C807CED7C0253
            ├── identifier
            ├── filelist_p0010001img_e.x360.bin
            └── white_p0010001img_e.x360.bin
        ├── 646ECC0C0C033417E47DE796103B3C035C09F9A453
            ├── identifier
            ├── filelist_p0000028img_e.x360.bin
            └── white_p0000028img_e.x360.bin
        ├── C90E72910539E9611579E174AC0A65EC9E0FEFC753
            ├── identifier
            ├── filelist_p0010002img_e.x360.bin
            └── white_p0010002img_e.x360.bin
        ├── 58D2695DF8A6B290B161A2CF02C0839B1873EEF353
            ├── identifier
            ├── filelist_p0000071img_e.x360.bin
            ├── filelist_p0000071scr_e.x360.bin
            ├── white_p0000071img_e.x360.bin
            └── white_p0000071scr_e.x360.bin
        ├── 0876C8EC6714B20EF0653968143F43F23D82A3E953
            ├── identifier
            ├── filelist_p0000020img_e.x360.bin
            └── white_p0000020img_e.x360.bin
        ├── 05CB47C2270FF7554CF06FA45FFBD9BEB967BCC953
            ├── identifier
            ├── filelist_p0000018img_e.x360.bin
            └── white_p0000018img_e.x360.bin
        ├── 67B4355D2786D2C25DC747074331E34A9FE7C6B653
            ├── identifier
            ├── filelist_p0000021img_e.x360.bin
            └── white_p0000021img_e.x360.bin
        ├── 964BB3DE37549CFBED10D175F281D20B1C12BB2E53
            ├── identifier
            ├── filelist_p0000019img_e.x360.bin
            └── white_p0000019img_e.x360.bin
        └── D9F4772A042CF18484A4DA956836CB4A341B01E353
            ├── identifier
            ├── filelist_p0000017img_e.x360.bin
            └── white_p0000017img_e.x360.bin
```

The first start compiles the game's shaders (~19'000 default shaders + ~17'000 variant shaders + ~26'000 intermediaries) on the console, it takes about 2 hours. Game will push additional shaders via executable on first run, it is advised to go to gameplay part, immediately close game and boot game again. You should get additional 400 shaders precompiled.

## Language packs

The port can show the game in a language the Xbox 360 release does not have. A language pack is one zip file in `/switch/fnxf_xiii-2/lang` on the SD card (for example `lang/pl.zip`). Every pack there is listed in the settings menu's Language row. The pack replaces the game's texts, any text the pack does not have come from its base language. Nothing of the game's files is changed: the pack is applied as the game reads them.

What a pack holds (only `language.ini` is required):

- `language.ini`: the language's name as the menu shows it (`name`), the game's language under it (`base`: english, german, french, spanish or italian), `credits`, and in `[port]` the port's own texts (settings menu, shader compilation screen) in that language
- `texts/`: the game's texts
- `glyphs/`: letters the game's fonts lack, as pictures (`glyphs.ini`: which character each one replaces, a PNG per font size)
- `images/`: translated pictures (location titles, tutorials, the title logo...) in place of the game's textures (`images.ini`: which texture each PNG replaces, by a hash of its data)
- `layouts/`: changes to the interface's layouts, where a translated picture needs more room (`layouts.ini`)
- `achievements.toml`: the achievements' names and descriptions for the achievement popup and the settings menu

The tools in `tools/` make the parts of a pack from the game's files (extracted from the game's archives, for example with WhiteBinTools): `ztr_to_texts.py` (texts), `font_export.py` (the fonts' letters, to draw new ones), `texture_export.py` (textures as PNGs, with the lines of `images.ini`), `lang_image_parts.py` (a translated picture cut down to the parts that changed) and `layout_diff.py` (a translation's layout changes). Each one describes its use at its top. They were done based on Polish fantranslation for PC release, other fantranslations may have used different approach that will need additional code to support it.

## Included language packs

- Polish -  made from the fan translation by the CosmoFF group ([www.balamb.pl](https://www.balamb.pl)): Em and Robin, tests by Em, Arf, Noel, Papa Belzemond and korni, with technical help from Albeoris and Jindrich "Kruci" Tomek ([rk-translations.cz](https://www.rk-translations.cz)). It is converted from their PC (Steam) release 1.0.1 (12 February 2023): texts, the Polish letters of the fonts, translated pictures and layouts. The achievements, boot menu and shader compiler texts were made by Claude. The pack is in this repository with the translators' permission. Support the translators:<br>[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buycoffee.to/ogrodbalamb)  [![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://paypal.me/balambpl)

## Best performance

1. Build with `build_switch_batched.bat`, start it on the console and let the shader pre-pass finish.
2. Build with `pgo_generate_switch_batched.bat` and start `fnxf_xiii-2_pgo.nro` on the console.
3. Skip intro video, start new game, skip video after 15 seconds, play normally (skip video mid run) until you get second dialogue choices, then exit the game.
4. Copy the `run_*.fxpg` files from the SD card's `/switch/fnxf_xiii-2/pgo` to `pgo/` in the project's root.
5. Build with `pgo_use_switch_o3_lto_batched.bat`. The final NRO is `out/fnxf_xiii-2/fnxf_xiii-2_o3_lto.nro`.

## Third-party code

- [reNut](https://github.com/masterspike52/reNut): the project this one started from, and its renderer
- [renut_nx_ultimate_base](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base): optimization passes
- [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk) (`sdk/` is a fork of it), itself derived from [Xenia](https://github.com/xenia-project/xenia)
- [XenosRecomp](https://github.com/hedge-dev/XenosRecomp) (reblue's fork): shader translation (modified version is stored in this repository)
- [plume](https://github.com/renderbag/plume): the rendering back end (modified version is stored in this repository)
- [uam](https://github.com/devkitPro/uam), with Mesa's GLSL compiler: the deko3d shader compiler (modified version is stored in this repository)
- AMD FidelityFX Super Resolution 3.1 (modded version) and 1.0
- PowerPC instruction tests of [Xenia Canary](https://github.com/xenia-canary/xenia-canary)
- FFmpeg, fmt, spdlog, toml++, inja, nlohmann/json, CLI11, SIMDe, libmspack, o1heap, xxHash, zstd, stb, utfcpp,
  tiny-AES-c, aes_128, smol-v, volk, Vulkan-Headers, VulkanMemoryAllocator
- devkitPro's devkitA64, libnx and deko3d (not in this repository)

Each keeps its own licence in its folder.

## Thanks

- recomp-nx for master (upstream) repository
- masterspike52 for reNut
- Tom Clay and the ReXGlue contributors
- the Xenia and Xenia Canary teams
- hedge-dev for XenonRecomp and XenosRecomp
- renderbag for plume
- fincs for deko3d and uam
- devkitPro and switchbrew for devkitA64 and libnx
- StevenSND for the Horizon layer of the ReXGlue fork
- AMD for FidelityFX Super Resolution
- the CosmoFF group for the Polish translation
- Claude for porting this
