<h1 align="center">Altair Embed 2024 - Model-Based Embedded Control IDE for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ea580c?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><i>Altair Embed 2024 - embedded control, code generation, block diagram simulation, hardware-in-the-loop</i></p>

<p align="center"><img src="./assets/cover.png" alt="Altair Embed 2024 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://nelsonemeka1985.github.io/altair-embed-2024/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## In 60 seconds

* Model-based embedded development environment that turns block diagrams into deployable C code.
* On day one you draw a control diagram, simulate it, and generate code for your target board.
* After you press Generate, you get C source plus a build report ready for your toolchain.

## First 3 clicks

1. Click File > New > Diagram to open a blank block diagram canvas.
2. Drag blocks from the Palette onto the canvas and wire them with the Signal tool.
3. Press Ctrl+B to build, then click Generate Code in the Build ribbon to emit C source.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New diagram |
| Ctrl+O | Open diagram |
| Ctrl+S | Save diagram |
| Ctrl+B | Build model |
| F5 | Start simulation |
| Shift+F5 | Stop simulation |
| Ctrl+G | Generate C code |
| Ctrl+R | Open scope viewer |
| Ctrl+Shift+H | Toggle hardware-in-the-loop mode |
| F1 | Open contextual help |

## Next steps

* **Target configuration** - Point the code generator at your compiler and board support package.
* **Scope tuning** - Add scopes and log signals to compare simulated and measured traces.
* **Library blocks** - Extend the palette with custom blocks from the block library manager.

## FAQ

### Can I run a model in real time on connected hardware?

Yes. Switch to hardware-in-the-loop mode and the diagram exchanges signals with the target over the configured interface.

### Which compilers does the code generator target?

The build settings expose a compiler selection panel, so you can point generation at the toolchain already installed on your machine.

### How do I compare simulation results against measured data?

Add scopes to the signals of interest, run the simulation, then overlay logged target data in the same scope window.
​
## Notes

Altair Embed is a trademark of Altair Engineering, Inc. Windows is a trademark of Microsoft Corporation. All other product names belong to their respective owners.

<!-- m:84ab2c2497 -->
