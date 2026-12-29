# test1

## Browser 3D tools

A reusable dependency set for future browser 3D builds. This repository contains a manifest and lockfile, not a demo or vendored library source.

| Tool | Version | Role |
| --- | --- | --- |
| Three.js | 0.187.0 | 3D rendering |
| Rapier | 0.21.0 | Physics |
| postprocessing | 6.39.6 | Visual effects |
| three.quarks | 0.18.0 | Particles |
| React Three Fiber | 9.8.2 | React renderer for Three.js |
| Drei | 10.7.9 | React Three Fiber helpers |
| React and React DOM | 19.2.0 | React peers |

The npm lockfile was generated with scripts disabled. In a cloned checkout, run `npm ci` when ready to install the locked dependencies. The libraries have not been installed or runtime-tested here.

Upstream licenses: Three.js, three.quarks, React Three Fiber, Drei, React and React DOM are MIT; Rapier is Apache-2.0; postprocessing is Zlib. Other engines and Blender MCP are separate workflows and are not included or connected here.
