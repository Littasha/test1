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

Upstream licenses: Three.js, three.quarks, React Three Fiber, Drei, React and React DOM are MIT; Rapier is Apache-2.0; postprocessing is Zlib. Other engines are separate workflows and are not included or connected here.

## Blender MCP (optional)

`requirements-blender.txt` pins the PyPI server `mcp-for-blender==2.7.0`. It does not vendor Blender, the add-on, or server dependencies. Blender and its add-on are separate prerequisites; see the [upstream setup instructions](https://github.com/ahujasid/blender-mcp).

On the current machine, Claude Desktop is configured for this server and a read-only `get_scene_info` query succeeded against the existing localhost-only Blender add-on. The client configuration is local, not carried by this repository; ChatGPT access is not verified. MCP can modify scenes and execute Python, so connect only trusted clients.
