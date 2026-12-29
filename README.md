<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-banner.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-banner-light.svg" />
    <img alt="TiTyBakaNeko — Ninomiya Yuno" src="./assets/hero-banner.svg" width="100%" />
  </picture>
</p>

## About

Independent developer building deterministic systems across embedded firmware and systems tooling.  
Focus: **Embedded** (`STM32 / CAN / FreeRTOS`) · **Systems & Tooling** (`C / Python / Linux`).  
Clean layered architecture, reproducible builds, and measurable verification over decorative complexity.

## Featured Projects

| Project | Summary | Core Stack |
| :--- | :--- | :--- |
| [**stm32&#8209;can&#8209;control&#8209;template**](https://github.com/TiTyBakaNeko/stm32-can-control-template)<br><sub>Starter Template · `Open Source` · `CI Passing`</sub> | Layered **STM32F4/F1 HAL** template separating BSP, actuator drivers (`M3508 / C620` CAN, UART serial servo), cascaded PID algorithms, IDLE-DMA `SBUS` decoding, CubeMX `.ioc` profiles, and strict C99 host unit tests. | `C99` · `STM32 HAL`<br>`CAN` · `PID` |
| [**SenTower**](https://github.com/TiTyBakaNeko/SenTower)<br><sub>Android / Desktop Game · `v1.3.0` · `Open Source`</sub> | Offline-first **watercolor paper-cut roguelike RPG** for Japanese mastery (Kana to JLPT N1) — **7,972** vocab entries, **511** grammar patterns, **57** graded passages, **2,689** offline dual-voice clips, touch Kana/sentence output drills, FSRS spaced repetition, and dual-source hot updates. | `Godot 4.8` · `GDScript`<br>`FSRS` · `Android` |

## Engineering Stack

| Domain | Technologies & Focus |
| :--- | :--- |
| **Embedded & Hardware** | `STM32F4` · `STM32F1` · `CubeMX / HAL` · `FreeRTOS` · `CAN (1 Mbps)` · `UART / DMA` · `SBUS` · `Cascaded PID` · `Serial Bus Servo` |
| **Languages & Systems** | `C99` · `Python` · `Bash / PowerShell` · `Linux` · `Git` · `Nginx` · `SVG` |
| **Workflow & QA** | `Layered Architecture` · `Strict C99 CI` · `Static Audits` · `Reproducible Builds` |

---

<p align="right">
  <sub><i>Ninomiya Yuno — 惑星が落ちる頃、あなたと私引かれあって。</i></sub>
</p>
