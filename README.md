Demo game, caution the template is a working version.

No proprietary library is needed: `lib/ngpcraft.lib` (free, MIT) replaces the original kit's
`system.lib` and `c900ml.lib` and is linked automatically by the makefile; `build.bat` no longer
asks for a `system.lib` path. `SET NGPC_LIB=official` in `build.bat` (or `make NGPC_LIB=official`) uses the original kit's libraries instead; `none` links no library. Sources and tests: [NgpCraft_Toolchain](https://github.com/Tixul/NgpCraft_Toolchain) (`toolchain/lib`).
