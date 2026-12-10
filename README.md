# phytozome GO WezTerm configuration

This repository owns the PHgo WezTerm configuration template. It defines the
desktop terminal settings and interaction shortcuts used by the main
application. The main app's wrapper scripts and packaging stay in
[`phytozome-go`](https://github.com/KiriKirby/phytozome-go).

## Use and releases

`wezterm.lua.template` is the editable source. Keep the literal
`__PHGO_BUILD_VERSION__` placeholder; the main packaging script replaces it
with the app version after downloading the pinned release asset. The release
asset is the same template file and is checked against the SHA-256 in the main
app's manifest.

This repository does not fork WezTerm or redistribute its executable. Windows,
Linux, and macOS terminal binaries continue to come from the official
[WezTerm releases](https://github.com/wezterm/wezterm/releases), pinned by the
application's packaging configuration.

The configuration uses WebGPU by default. On Linux only, a detected VirtualBox
`SVGA3D` adapter uses WezTerm's GPU backed OpenGL front end because that adapter
reports no usable WebGPU compute workgroups and otherwise cannot create a
window. Other adapters keep the WebGPU renderer.

## License

PHgo-authored configuration is covered by CPAL-1.0. WezTerm remains under its
own upstream license.
