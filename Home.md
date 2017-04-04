## Building and Installing
 * Create a build directory:
  * `$ mkdir build && cd build`
 * Run meson with prefix /usr:
  * `$ meson --prefix /usr`
 * Run ninja:
  * `$ ninja`
  * `$ sudo ninja install`

## Generating Vapi
`vapigen --library Emeus-1.0 --pkg gtk+-3.0 /usr/share/gir-1.0/Emeus-1.0.gir`

## Compiling Vala Test File
Source Code is in `examples` directory. 
`valac --pkg gtk+-3.0 --pkg Emeus-1.0 test.vala`