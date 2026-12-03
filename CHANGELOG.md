## [1.0.5] - 2026-12-02

### Changed
- Updated README with full 9/9 platform install matrix and published updated software docs.

## [1.0.4] - 2026-12-02

### Added
- **Cross-Platform 9/9 Packaging (`Makefile`, `.github/workflows/ci.yml`)**:
  - Added Windows MinGW64 link flags (`-lstele`, `-Wl,--export-all-symbols`) and enabled Arch Linux (`pacman`), Windows (`winget` + Scoop), Android (`android-lib`), and iOS (`ios-lib` + SwiftPM XCFramework) packaging alongside `deb`, `apk`, `rpm`, `brew`, and `openbsd`.

### Changed
- **Portable `libstele/mk` Build Modernization (`Makefile`, `Doxyfile`, `.github/workflows/ci.yml`)**: Migrated to `include ttypt/include.mk` via Make search paths, dropped legacy `../mk` fallback, adopted `CFLAGS-LIB`/`CFLAGS-BIN` in `objects-set.mk`, updated `Doxyfile` `@INCLUDE` to `../libstele/mk/Doxyfile`, and added explicit `libstele` packaging dependencies in CI (`bbfb228`, `5be76b8`, `b717b88`, `af44380`, `1e2a312`).
- Refactored stllog logging comments, removed add-prefix paths, and cleaned dependencies.

## [1.0.3]

- **Two-Header Architecture (`<nd/seat-types.h>`)**:
  - Extracted public types header `<nd/seat-types.h>` defining furniture states.
  - Removed `SEAT_IMPL` preprocessor guards.
- **Documentation**:
  - Standardized README with man-src, art, and modder guide.

## [1.0.2]

- **The sibling `-I` lines are gone.** `CFLAGS += -I$(shell cd .. && pwd)/…`
  pointed at the axil-nd/nd sibling checkouts and only existed for a dev
  build: in CI those directories do not exist and every header comes from the
  installed packages named in `.github/workflows/ci.yml`. The build now
  resolves `<nd/…>` the way a packager sees it.
- **macOS: link with `-undefined dynamic_lookup`.** macOS `ld` rejects
  undefined symbols in a shared library, but `WARN` needs `stllog` — an
  engine-provided function pointer resolved at `dlopen` time (Linux allows
  this by default). `-undefined dynamic_lookup` is the Darwin equivalent, set
  as `LDFLAGS-libnd-seat-Darwin` so no other platform is affected.

## [1.0.0]

- **nd-seat is now an installable library rather than a build artifact of
  the engine.** It builds and installs exactly two files,
  `lib/libnd-seat.so` and `include/nd/seat.h`, following the same layout as
  `axil-tty` and `axil-auth`, and the same layout `nd-core` was converted to
  first. Previously `make` produced a `seat.so` named by the engine's
  `mods.load` and installed nothing. There is no `lib/nd-seat.so` symlink:
  `mods.load` names this module `libnd-seat`, the installed filename, and
  `module_load_path()` only appends `.so`.

- **The link line is libxylem alone.** `LDLIBS := -lxylem`; the engine is not
  linked. `NEEDED` is `libxylem.so` and `libc.so.6`.

- **The seat query is declared in `<nd/seat.h>`.** `sitting` is `XY_DECL`'d
  there; this TU defines `SEAT_IMPL` because it `XY_IMPL`s the same name,
  and defines `FIGHT_IMPL` because it co-implements `on_will_attack`
  (stand up, pass the hit through) from `<nd/fight.h>`.

- **`call_verb`/`call_verb_to` never existed** and are gone from the port;
  sit/stand messages go out as `nd_printf` + `nd_rwrite` via `OBJ.location`.

- **Dropped the `nd-mod.mk` dependency.** `nd-mod.mk` has now been deleted.
