# HMI Manifest

This repository is the single place where the West manifest files for all platforms are maintained.

The repository is hosted in three locations, kept in sync:

- Internal Gerrit: `ssh://cn4soc.rtkbf.com:29418/hmi/manifest`
- Gitee (public): `https://gitee.com/realmcu/hmi-manifest.git`
- GitHub (public): `https://github.com/realmcu/HMI-MANIFEST.git`

Accordingly, every open-sourced project provides up to three manifests:

- `<project>-gerrit.yml`: points at the internal Gerrit repositories
- `<project>-gitee.yml`: points at the public Gitee repositories (only for some projects)
- `<project>-github.yml`: points at the public GitHub repositories (only for some projects)

## Table of contents

- [Prerequisites](#prerequisites)
- [Project maturity](#project-maturity)
- [Repository layout](#repository-layout)
- [Simulator manifests (`simulator/`)](#simulator-manifests-simulator)
  - [HoneyGUI PC simulator](#honeygui-pc-simulator)
- [Watch](#watch)
  - [RTL8773GTP Watch 360360](#rtl8773gtp-watch-360360)
- [Wristband](#wristband)
  - [RTL8762D Wristband](#rtl8762d-wristband)
- [Dashboard](#dashboard)
  - [RTL8773E Dashboard](#rtl8773e-dashboard)
  - [RTL8773G Dashboard](#rtl8773g-dashboard)
  - [RTL8721F Dashboard](#rtl8721f-dashboard)
- [eBadge](#ebadge)
  - [RTL8773E eBadge](#rtl8773e-ebadge)
  - [RTL8773G eBadge](#rtl8773g-ebadge)
  - [RTL8773G + RTL8711F eBadge](#rtl8773g--rtl8711f-ebadge)
  - [RTL8783GBF eBadge](#rtl8783gbf-ebadge)
- [Other products](#other-products)
  - [RTL8773G Deskmate](#rtl8773g-deskmate)
  - [RTL8773G Smarthome](#rtl8773g-smarthome)
  - [RTL8773G Chargebox](#rtl8773g-chargebox)
  - [RTL8762D LVGL HMI](#rtl8762d-lvgl-hmi)
  - [RTL8773G LVGL HMI](#rtl8773g-lvgl-hmi)
  - [RTL87X2G LVGL HMI](#rtl87x2g-lvgl-hmi)
- [Demo manifests (`demo/`)](#demo-manifests-demo)
  - [RTL8773G CLAW](#rtl8773g-claw)
  - [RTL8783G Wi-Fi demo](#rtl8783g-wifi-demo)
  - [RTL8783G z2plus](#rtl8783g-z2plus)
  - [RTL8773G 8189NIC](#rtl8773g-8189nic)
- [Automated-test manifests (`autotest/`)](#automated-test-manifests-autotest)
  - [RTL8783GBF EVB HoneyGUI](#rtl8783gbf-evb-honeygui)
- [Test manifests (`test/`)](#test-manifests-test)
  - [RTL8773G HMI integrated](#rtl8773g-hmi-integrated)
  - [RTL8783GBF EVB WH](#rtl8783gbf-evb-wh)
  - [RTL8773GTP eBadge WH](#rtl8773gtp-ebadge-wh)
  - [RTL87X3G Mijia](#rtl87x3g-mijia)
- [Reporting problems](#reporting-problems)

## Prerequisites

| Tool | Version | Check |
| --- | --- | --- |
| `git` | ≥ 2.20 | `git --version` |
| `python3` | ≥ 3.8 | `python3 --version` |
| `west` | ≥ 1.2 | `west --version` |

The public manifests (`-gitee.yml` and `-github.yml`) fetch over HTTPS and need no account, access
token or SSH key — anyone can clone them. Only the internal Gerrit manifests (`-gerrit.yml`) use SSH
and require a key registered on the Gerrit server. If a public manifest still lists
`ssh://git@gitee.com`, either register a key or replace the base with `https://gitee.com`.

## Project maturity

| Project | Maturity |
| --- | --- |
| RTL8773E Dashboard | Released |
| RTL8773G Dashboard | Released |
| RTL8773G Chargebox | Released |
| RTL8773G Smarthome | In development |
| RTL8773G + RTL8711F eBadge | In development |
| RTL8721F Dashboard | In development |
| RTL8762D LVGL HMI | In development |
| RTL8762D Wristband | In development |
| RTL8773E eBadge | Internal use |
| RTL8773G eBadge | Internal use |
| RTL8783GBF eBadge | Internal use |
| RTL8773GTP Watch 360360 | Internal use |
| RTL8773G Deskmate | Internal use |

Manifests are published for the projects above so the sources and their history are available.
A project listed as in development or for internal use is not a released product, and its manifest
may change without notice.

## Repository layout

- `watch/`: watch manifests
- `wristband/`: wristband manifests
- `dashboard/`: dashboard manifests grouped by chip family
- `ebadge/`: eBadge manifests grouped by chip family
- `deskmate/`: deskmate manifests
- `smarthome/`: smart-home manifests
- `chargebox/`: charging-case manifests
- `lvgl/`: LVGL HMI manifests
- `demo/`: manifests for demo and sample projects (CLAW, z2plus, 8189 NIC, etc.)
- `simulator/`: manifests for PC simulator workspaces (HoneyGUI)
- `autotest/`: manifests used only by automated tests
- `test/`: temporary manifests for development and debugging (personal branches, EVB bring-up, etc.); not recommended for external users
- `scripts/`: release verification scripts

Product directories use lowercase names. Every manifest has an explicit source suffix such as
`-gerrit`, `-gitee`, or `-github`; channel variants are not separate directories.

> When using these files, pass the matching relative path to `--mf`, for example `--mf demo/rtl8773g-claw-gerrit.yml`.

## Simulator manifests (`simulator/`)

---

### HoneyGUI PC simulator

A PC-only HoneyGUI workspace: the engine plus the demo applications under
`HoneyGUI/example`, which is where HoneyGUI's SCons/CMake build looks for demos.
The public mirrors publish `example` as a git submodule, so no manifest is
needed there — a recursive clone fetches both repositories.

**GitHub (public):**
```bash
git clone --recursive https://github.com/realmcu/HoneyGUI.git
```

**Gitee (public):**
```bash
git clone --recursive https://gitee.com/realmcu/HoneyGUI.git
```

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf simulator/honeygui-simulator-gerrit.yml .
west update
```

**Build and run (Linux/WSL):**
```bash
cd HoneyGUI/simulator/win32
scons
./gui
```

**Build and run (Windows, MinGW-w64):**
```cmd
cd HoneyGUI\simulator\win32
scons
gui.exe
```

The checked-in `.config` builds the Image Widget demo. To pick another demo,
run `menuconfig ../../Kconfig.gui` from `simulator/win32` before building; the
demo list comes from `HoneyGUI/example/Kconfig`, so it only appears when the
examples repository is present. `scons -c` cleans the build. Linux links against
the system SDL2 (`libsdl2-dev`); Windows links against the prebuilt SDL2 under
`HoneyGUI/lib/sim`.

---

## Watch

### RTL8773GTP Watch 360360

Smartwatch application for the RTL8773GTP, with a 360×360 display.

The Gerrit manifest follows the internal SDK baseline and uses the
`realtek-main-v3.7` Zephyr branch. The Gitee and GitHub manifests use the public
`rtkconnectivity/rtl87x3g-zsdk` release tag `watch/v1.14.3.2`.

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf watch/rtl8773gtp-watch-360360-gerrit.yml .
west update
```

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@gitee.com:realmcu/hmi-manifest.git --mr master --mf watch/rtl8773gtp-watch-360360-gitee.yml .
west update
```

**GitHub (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@github.com:realmcu/HMI-MANIFEST.git --mr master --mf watch/rtl8773gtp-watch-360360-github.yml .
west update
```

**Gitee/GitHub SDK release assets:**

The public watch SDK keeps `bin/` and `tools/` in GitHub Releases. After `west
update`, fetch and verify them before building:

```bash
python3 zephyrproject/realtek-app/fetch_assets.py
```

**Build prerequisites:**

The watch UI repository does not track Designer-generated sources. Generate the
UI before building so these directories are populated:

- `ui/src/generated/`
- `ui/src/ui/`
- `ui/src/callbacks/`

The Gitee manifest contains `gsensor-algorithm`. The current GitHub manifest
does not include it because no public GitHub mirror is available, so that
dependency must be provided separately before building the HMI application.

**Build (Linux/macOS):**

```bash
export ZEPHYR_SDK_INSTALL_DIR=<zephyr-sdk-path>
export ZEPHYR_TOOLCHAIN_VARIANT=zephyr
scripts/build.sh -p
```

The Gerrit workspace has been verified with Zephyr SDK 0.16.8. The generated
firmware is written to `applications/bin/`.

**Build (Windows/CMake):**

```bat
py -3.13 -m venv .venv
.venv\Scripts\activate.bat
python -m pip install -r zephyrproject\zephyr\scripts\requirements-base.txt

cmake -S applications -B applications\build-venv -G Ninja -DBOARD=rtl87x3g_evb -DPython3_EXECUTABLE="%CD%\.venv\Scripts\python.exe"
cmake --build applications\build-venv --parallel 8
```

---

## Wristband

### RTL8762D Wristband

Wristband application workspace for the RTL8762D.

| Component | Internal Gerrit | Gitee |
| --- | --- | --- |
| SDK | `HoneyComb` (`sbee2-sdk-v0`) → `honeycomb/` | `realmcu/rtl8762d-hmi-sdk` (`master`) → `sdk/` |

The manifests currently mount only the SDK. The wristband application project
will be added once its repository and branch are available.

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf wristband/rtl8762d-wristband-gerrit.yml .
west update
```

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@gitee.com:realmcu/hmi-manifest.git --mr master --mf wristband/rtl8762d-wristband-gitee.yml .
west update
```

**GitHub:** not open-sourced yet

---

## Dashboard

### RTL8773E Dashboard

HMI dashboard application for the RTL8773E: an instrument-cluster display with GUI, OTA updates and
a designer-based UI.

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf dashboard/rtl8773e-dashboard-gerrit.yml .
west update
```

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m https://gitee.com/realmcu/hmi-manifest.git --mr master --mf dashboard/rtl8773e-dashboard-gitee.yml .
west update
```

**GitHub (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m https://github.com/realmcu/HMI-MANIFEST.git --mr master --mf dashboard/rtl8773e-dashboard-github.yml .
west update
```

**Build:** MDK (Keil) or GCC via `west build`

---

### RTL8773G Dashboard

HMI dashboard application for the RTL8773G.

**Internal Gerrit:** no standalone internal manifest is currently provided.

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m https://gitee.com/realmcu/hmi-manifest.git --mr master --mf dashboard/rtl8773g-dashboard-gitee.yml .
west update
```

**GitHub (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m https://github.com/realmcu/HMI-MANIFEST.git --mr master --mf dashboard/rtl8773g-dashboard-github.yml .
west update
```

**Build:**
```bash
python3 zephyrproject/realtek-app/fetch_assets.py
cd dashboard
west build -b rtl87x3g_sample -p
```

---

### RTL8721F Dashboard

Dashboard application for the RTL8721F on the Ameba platform, with the UI in HoneyGUI.

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf dashboard/rtl8721f-dashboard-gerrit.yml .
west update
```

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m https://gitee.com/realmcu/hmi-manifest.git --mr master --mf dashboard/rtl8721f-dashboard-gitee.yml .
west update
```

**GitHub (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m https://github.com/realmcu/HMI-MANIFEST.git --mr master --mf dashboard/rtl8721f-dashboard-github.yml .
west update
```

**Build (Linux):**
```bash
cd ameba-rtos
source env.sh
ameba.py SOC RTL8721F
ameba.py menuconfig
ameba.py build
```

**Build (Windows):**
```bash
cd ameba-rtos
env.bat
ameba.py SOC RTL8721F
ameba.py menuconfig
ameba.py build
```

---

## eBadge

### RTL8773E eBadge

Electronic badge application for the RTL8773E.

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf ebadge/rtl8773e-ebadge-gerrit.yml .
west update
```

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@gitee.com:realmcu/hmi-manifest.git --mr master --mf ebadge/rtl8773e-ebadge-gitee.yml .
west update
```

**GitHub (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@github.com:realmcu/HMI-MANIFEST.git --mr master --mf ebadge/rtl8773e-ebadge-github.yml .
west update
```

**Build:** Keil (MDK)

---

### RTL8773G eBadge

Electronic badge application for the RTL8773G.

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf ebadge/rtl8773g-ebadge-gerrit.yml .
west update
```

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@gitee.com:realmcu/hmi-manifest.git --mr master --mf ebadge/rtl8773g-ebadge-gitee.yml .
west update
```

**GitHub:** not open-sourced yet

**Build:**
```bash
cd zephyrproject
west build -b rtl87x3g_evb realtek-app/applications/eBadge_8773g
```

---

### RTL8773G + RTL8711F eBadge

Electronic badge application combining the RTL8773G and the RTL8711F for the wireless link.

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf ebadge/rtl8773g-rtl8711f-ebadge-gerrit.yml .
west update
```

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@gitee.com:realmcu/hmi-manifest.git --mr master --mf ebadge/rtl8773g-rtl8711f-ebadge-gitee.yml .
west update
```

**GitHub:** not open-sourced yet

**Build:**
```bash
cd zephyrproject
west build -b rtl87x3g_evb realtek-app/applications/eBadge_8773g_8711f
```

---

### RTL8783GBF eBadge

Electronic badge application for the RTL8783GBF.

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf ebadge/rtl8783gbf-ebadge-gerrit.yml .
west update
```

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@gitee.com:realmcu/hmi-manifest.git --mr master --mf ebadge/rtl8783gbf-ebadge-gitee.yml .
west update
```

**GitHub (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@github.com:realmcu/HMI-MANIFEST.git --mr master --mf ebadge/rtl8783gbf-ebadge-github.yml .
west update
```

**Build:**
```bash
cd zephyrproject
west build -b rtl87x3g_evb realtek-app/applications/eBadge
```

---

## Other products

### RTL8773G Deskmate

Desktop companion device application for the RTL8773G.

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf deskmate/rtl8773g-deskmate-gerrit.yml .
west update
```

**Gitee / GitHub:** not open-sourced yet

**Build:**
```bash
west build -b rtl87x3g_evb zephyrproject/realtek-app/applications/deskmate
```

---

### RTL8773G Smarthome

Smart-home control panel application for the RTL8773G.

> ⚠️ In development. Not yet ready for production use.

**Internal Gerrit:** no standalone internal manifest is currently provided.

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@gitee.com:realmcu/hmi-manifest.git --mr master --mf smarthome/rtl8773g-smarthome-gitee.yml .
west update
```

**GitHub (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@github.com:realmcu/HMI-MANIFEST.git --mr master --mf smarthome/rtl8773g-smarthome-github.yml .
west update
```

**Build:**
```bash
west build -b rtl87x3g_evb zephyrproject/realtek-app/applications/smarthome
```

---

### RTL8773G Chargebox

Charging-case application for the RTL8773G.

**Internal Gerrit:** no standalone internal manifest is currently provided.

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@gitee.com:realmcu/hmi-manifest.git --mr master --mf chargebox/rtl8773g-chargebox-gitee.yml .
west update
```

**GitHub (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@github.com:realmcu/HMI-MANIFEST.git --mr master --mf chargebox/rtl8773g-chargebox-github.yml .
west update
```

**Build:**
```bash
python3 zephyrproject/realtek-app/fetch_assets.py
cd zephyrproject/realtek-app/applications/chargebox
west build -b rtl87x3g_evb
```

---

### RTL8762D LVGL HMI

An RTL8762D HMI project built on LVGL v9. Made up of the following components:

| Component | Internal Gerrit | Gitee |
| --- | --- | --- |
| SDK | `HoneyComb` (`sbee2-sdk-v0`) → `honeycomb/` | `realmcu/rtl8762d-hmi-sdk` (`master`) → `sdk/` |
| Wearable | HoneyComb submodule → `honeycomb/sdk/src/app/Wearable` | `realmcu/wearable` (`master`) → `sdk/src/app/Wearable` |
| LVGL | HoneyComb submodule → `honeycomb/sdk/src/app/lvgl` | `realmcu/lvgl` (`lvgl_v9`) → `sdk/src/app/lvgl` |
| HMI application | `HoneyRepo/hmi` (`rtl8762d-lvgl-hmi`) → `honeycomb/sdk/board/evb_stack_img/lvgl_hmi` | `realmcu/hmi` (`rtl8762d-lvgl-hmi`) → `sdk/board/evb_stack_img/lvgl` |

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf lvgl/rtl8762d-lvgl-hmi-gerrit.yml .
west update
```

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@gitee.com:realmcu/hmi-manifest.git --mr master --mf lvgl/rtl8762d-lvgl-hmi-gitee.yml .
west update
```

**GitHub:** not open-sourced yet

**Build:** open `sdk/board/evb_stack_img/lvgl/mdk/project.uvprojx` in Keil and build.

---

### RTL8773G LVGL HMI

**GitHub (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m https://github.com/realmcu/HMI-MANIFEST.git --mr master --mf lvgl/rtl8773g-lvgl-hmi-github.yml .
west update
```

**Build:**
```bash
cd zephyrproject
west build -b rtl87x3g_sample samples/lvgl -p
```

---

### RTL87X2G LVGL HMI

An RTL87X2G HMI project built on LVGL v9 (480 × 480 RGB panel, 280 × 456 QSPI optional), made up of the following components:

| Component | Internal Gerrit | Gitee |
| --- | --- | --- |
| SDK | `HoneyRepo/sdk` (`bee4-sdk-v1.7.0`) → `beeSDK/` | `realmcu/rtl87x2g-hmi-sdk` (`master`) → `sdk/` |
| Wearable | `Wearable` (`master`) → `beeSDK/subsys/wearable` | `realmcu/wearable` (`master`) → `sdk/subsys/wearable` |
| LVGL | `HoneyRepo/lvgl` (`lvgl_v9`) → `beeSDK/subsys/lvgl` | `realmcu/lvgl` (`lvgl_v9`) → `sdk/subsys/lvgl` |
| I/O driver | `HoneyRepo/driver` (`driver-bee-sdk`) → `beeSDK/bsp/driver` | — |
| Display driver | `HoneyRepo/driver/display` (`master`) → `beeSDK/subsys/display` | `realmcu/display` (`master`) → `sdk/subsys/display` |
| HMI application | `HoneyRepo/hmi` (`rtl87x2g-lvgl-hmi`) → `beeSDK/applications/lvgl` | `realmcu/hmi` (`rtl87x2g-lvgl-hmi`) → `sdk/applications/lvgl` |

The Gitee manifest lays the workspace out in the same way as the internal one; only the remote host differs.

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf lvgl/rtl87x2g-lvgl-hmi-gerrit.yml .
west update
```

**Gitee (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m git@gitee.com:realmcu/hmi-manifest.git --mr master --mf lvgl/rtl87x2g-lvgl-hmi-gitee.yml .
west update
```

**GitHub:** not open-sourced yet

**Build:** open `sdk/applications/lvgl/proj/mdk/project.uvprojx` in Keil and build.

---

## Demo manifests (`demo/`)

---

### RTL8783G Wi-Fi demo

RTL8783G demo that powers the z2plus Wi-Fi module, connects it to an AP and
bridges a TCP server on the chip to SDIO. See `applications/README.md` in the
`rtl8783g-wifi-demo` branch for details, prebuilt images and flash steps.

**GitHub (public):**
```bash
mkdir <workspace> && cd <workspace>
west init -m https://github.com/realmcu/HMI-MANIFEST.git --mr master --mf demo/rtl8783g-wifi-demo-github.yml .
west update
```

**Build:**
```bash
cd applications
west build -b rtl87x3g_watch/rtl8783gbf
```

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf demo/rtl8783g-wifi-demo-gerrit.yml .
west update
```

---

### RTL8773G CLAW

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf demo/rtl8773g-claw-gerrit.yml .
west update
```

**Build:**
```bash
cd zephyrproject
west build -b rtl87x3g_watch/rtl8783gbf realtek-app/applications/claw/RustMcuClaw/mcu
```

---

### RTL8783G z2plus

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf demo/rtl8783g-z2plus-gerrit.yml .
west update
```

**Build:**
```bash
cd zephyrproject
west build -s realtek-app/applications/z2plusTCPUDP -b rtl87x3g_watch/rtl8783gbf -d build/z2plusTCPUDP
```

---

### RTL8773G 8189NIC

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf demo/rtl8773g-8189-gerrit.yml .
west update
```

**Build:**
```bash
cd zephyrproject
west build -b rtl87x3g_watch/rtl8783gbf realtek-app/applications/wifi_nic_sdio
```

---

## Automated-test manifests (`autotest/`)

> The manifests in this directory give automated test jobs a fixed set of projects. Do not use them as production configurations.

---

### RTL8783GBF EVB HoneyGUI

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf autotest/rtl8783gbf-evb-honeygui-gerrit.yml .
west update
```

**Build:** (this manifest checks the app out to `applications/` at the workspace root, not under `zephyrproject/`)
```bash
cd applications
west build -b rtl87x3g_evb
```

**Flash:**

> On a blank chip, on the first flash, or when the runtime needs updating, flash the RTL8783G runtime first:

```bash
cd applications
CHIP=RTL8783G scripts/flash-runtime-linux.sh /dev/ttyUSB0  # Linux
```

```bat
cd applications
set CHIP=RTL8783G && scripts\flash-runtime-win32.bat COM3  :: Windows
```

> Then flash the app. For later app-only updates, run this step alone:

```bash
cd applications
scripts/flash-linux-app.sh /dev/ttyUSB0  # Linux
```

```bat
cd applications
scripts\flash-win32-app.bat COM3         :: Windows
```

Adjust the Linux port `/dev/ttyUSB0` or the Windows COM port `COM3` to match your actual connection.

---

## Test manifests (`test/`)

> ⚠️ The manifests in this directory are for internal development and testing only (personal branches, EVB bring-up, and so on). They may be unstable and are meant only for the developers concerned.

---

### RTL8773G HMI integrated

Single workspace carrying the shared HMI SDK repositories plus the Smarthome,
Dashboard and Chargebox applications, for building several targets in one tree.

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf test/rtl8773g-hmi-gerrit.yml .
west update
```

**Build:** from the target's directory, with board `rtl87x3g_sample` for
`samples/*` and `rtl87x3g_evb` for `applications/*`.

```bash
west build -b <board>
```

The Dashboard's `ui_design/` comes from GitHub, not the internal Gerrit.

---

### RTL8783GBF EVB WH

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf test/rtl8783gbf-evb-wh-gerrit.yml .
west update
```

**Build:** (this manifest checks the app out to `applications/` at the workspace root, not under `zephyrproject/`)
```bash
cd applications
west build -b rtl87x3g_evb
```

---

### RTL8773GTP eBadge WH

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf test/rtl8773gtp-ebadge-wh-gerrit.yml .
west update
```

**Build:** (this manifest checks the app out to `applications/` at the workspace root, not under `zephyrproject/`)
```bash
cd applications
west build -b rtl87x3g_evb
```

**Flash:**

> Flash the runtime before the first app flash:

```bash
cd applications
scripts\flash-runtime-win32.bat COM3     # Windows, first time
scripts/flash-runtime-linux.sh /dev/ttyUSB0  # Linux, first time
```

> Afterwards, flash the app only:

```bash
cd applications
scripts\flash-win32-app.bat COM3           # Windows
scripts/flash-linux-app.sh /dev/ttyUSB0    # Linux
```

---

### RTL87X3G Mijia

**Internal Gerrit:**
```bash
mkdir <workspace> && cd <workspace>
west init -m ssh://cn4soc.rtkbf.com:29418/hmi/manifest --mr master --mf test/rtl87x3g-mijia-gerrit.yml .
west update
```

**Build:**
```bash
cd zephyrproject
west build -b rtl87x3g_evb realtek-app/applications/mijia
```

---

> Note: when you use a Gitee or GitHub manifest, the repository layout differs from the internal one (the SDK lives under `sdk/` or `RTL8773EP/`, for example). The `path` field in the matching `*-gitee.yml` is authoritative.

## Reporting problems

Please include the manifest name, the exact command you ran, the failing project from `west update`,
and the first build error.
