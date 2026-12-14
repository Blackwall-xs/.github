<p align="center">
  <img src="https://raw.githubusercontent.com/Blackwall-xs/.github/main/assets/banner.png" alt="Blackwall: Xbox Series X|S title runner for Windows x64" width="100%">
</p>

<p align="center">
  <a href="https://blackwall-xs.github.io/blackwall-site/">Project site</a> ·
  <a href="https://github.com/Blackwall-xs/blackwall-core">Core</a> ·
  <a href="https://github.com/Blackwall-xs/blackwall-plan-tasks">Plan and tasks</a> ·
  <a href="https://discord.gg/eeuYhcP3av">Discord</a>
</p>

**Blackwall** is an experimental, open-source native x64 title runner for Xbox Series X|S (Scarlett / Gen9 Game Core) software. It is not an emulator. It emulates no console CPU and no console hardware.

Gen9 Xbox executables are native x86-64 PE32+ binaries built for Microsoft's Game Development Kit. Blackwall maps a title's own code into a Windows x64 process and translates the console OS, the Game Core runtime, the unified memory model and the `d3d12_xs` graphics stack onto a PC. RDNA2 shader containers are lifted to DXIL.

<p align="center">
  <img src="https://raw.githubusercontent.com/Blackwall-xs/.github/main/assets/architecture.png" alt="Blackwall runtime shape: Gen9 title, host translation layer, Windows PC" width="100%">
</p>

## Status

No title runs end to end today. The loader, the XMem memory layer, the `d3d12_xs` to PC D3D12 layer, the RDNA2 to DXIL lifter and the shim DLLs exist and are exercised by the test suite. The path from booting a real package to a presentable frame is under active development, tracked in the [plan repo](https://github.com/Blackwall-xs/blackwall-plan-tasks) and on the [project board](https://github.com/orgs/Blackwall-xs/projects/1).

## Repositories

| Repository | What it is |
|---|---|
| [blackwall-core](https://github.com/Blackwall-xs/blackwall-core) | The runner itself: PE loader, XMem, `d3d12_xs` to PC D3D12, RDNA2 to DXIL, test suite. C++20 / CMake, GPL-3.0-or-later. |
| [blackwall-site](https://github.com/Blackwall-xs/blackwall-site) | The project site: status, gates and technical overview. Vue, Vite, Tailwind. |
| [blackwall-plan-tasks](https://github.com/Blackwall-xs/blackwall-plan-tasks) | Roadmap, ADRs, PR classes and the delivery rules the project runs on. |

## Build

Build requirements, exact commands and the test matrix live in the [core README](https://github.com/Blackwall-xs/blackwall-core#readme).

## Contributing

Read [CONTRIBUTING.md](https://github.com/Blackwall-xs/blackwall-core/blob/main/CONTRIBUTING.md) and the plan repo rules before opening a pull request. Two maintainers review and merge. Everything goes through a pull request.

## Legal

Blackwall does not include, decrypt or distribute any proprietary Microsoft, Xbox or game binaries, keys, firmware or commercial assets. All automated tests run against synthetic x86-64 PE titles built from source in the public repositories. Running a commercial title requires your own legally obtained copy.
