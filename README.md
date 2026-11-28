<div align="center">

<img src="assets/opentex.svg" width="92" alt="OpenTex logo">

# OpenTex Connect

**Tu biblioteca. Tus dispositivos. Tu ritmo.**

Aplicación de escritorio local-first para lectura y estudio, vinculada con [OpenTex Android](https://github.com/Kuritomay/opentex).

![Linux](https://img.shields.io/badge/Platform-Linux-596579?style=flat-square&logo=linux&logoColor=white)
![Material 3](https://img.shields.io/badge/Design-Material%203-657c80?style=flat-square)
![Status](https://img.shields.io/badge/Status-En%20desarrollo-82734e?style=flat-square)

[Visión](#visión) · [Experiencia](#experiencia) · [Arquitectura](#arquitectura) · [Roadmap](#roadmap)

</div>

---

> **Estado:** proyecto en fase inicial de diseño y desarrollo. Las características siguientes describen los objetivos, no una versión publicada.

## Visión

OpenTex Connect lleva tu biblioteca de estudio a Linux. Lee en el teléfono, continúa en la computadora y conserva tus documentos y avances sin depender de servicios externos.

## Experiencia

| Biblioteca | Lector | Connect |
| :--- | :--- | :--- |
| PDF y libros locales | Lectura inmersiva | Vinculación mediante QR |
| Carpetas y búsqueda | Notas y subrayados | Wi-Fi y hotspot |
| Disponibilidad offline | Progreso y marcadores | Sincronización cifrada |

La interfaz seguirá Material Design 3, con temas claros y oscuros, colores adaptables, iconografía compacta y prioridad absoluta al contenido.

## Arquitectura

```mermaid
flowchart LR
    A["OpenTex Android<br/>Room + archivos locales"] <-->|"Red local · TLS"| B["OpenTex Connect<br/>SQLite + archivos locales"]
    A --- C["OpenTex Web"]
```

Stack propuesto: Tauri 2, Rust, React, TypeScript, SQLite y PDF.js. CachyOS y Arch Linux serán los primeros objetivos de distribución.

## Sincronización

El diseño contempla operaciones idempotentes, detección de conflictos, verificación SHA-256 y transferencias reanudables. Las anotaciones concurrentes deben conservarse; los respaldos deben protegerse de eliminaciones accidentales. El cliente nativo utilizará transporte autenticado y cifrado.

## Roadmap

- [ ] Biblioteca local y lector PDF.
- [ ] Material Design 3 y temas adaptables.
- [ ] Vinculación QR y conexión autenticada.
- [ ] Sincronización de archivos y progreso.
- [ ] Anotaciones, notas y flashcards.
- [ ] Recuperación de conflictos y respaldos.
- [ ] Paquetes para CachyOS / Arch Linux.

## Ecosistema

[OpenTex Android](https://github.com/Kuritomay/opentex) · [OpenTex Connect](https://github.com/Kuritomay/OpenTex-Connect)

---

<div align="center"><sub>OpenTex · El conocimiento no pertenece a un dispositivo.</sub></div>
