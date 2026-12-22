<p align="center">
  <img src="port/assets/icon.png" alt="" width="128" height="128">
</p>

<h1 align="center">Almac Code</h1>

<p align="center">
  Visual Studio Code, rebuilt in Rust, with an Almac look
</p>

<p align="center">
  <a href="#download"><b>Download</b></a>
  &nbsp;·&nbsp;
  <a href="#whats-different">What's different</a>
  &nbsp;·&nbsp;
  <a href="#performance">Performance</a>
  &nbsp;·&nbsp;
  <a href="#coverage">Coverage</a>
  &nbsp;·&nbsp;
  <a href="#build">Build</a>
</p>

VS Code 1.151.0 rebuilt as a native app in Rust on [GPUI](https://www.gpui.rs). The workbench, editor and services are Rust; extensions run unchanged in VS Code's own extension host, on Bun, and come from Open VSX. Same keyboard, mouse, settings and extension API as VS Code. VS Code itself is a plain checkout of its release tag that the build reads and never edits.

Almac Code is the editor of the Almac family ([Almac Browruster](https://github.com/Alianama/almac-browruster)) and the successor of [Almac Coderuster](https://github.com/Alianama/coderusterruster). It is built on [RSCode](https://github.com/rokartur/rscode) by Artur Rok, and installs RSCode's extensions unchanged.

## What's different

- **Almac themes:** the nine Almac pixel skins as color themes (Preferences: Color Theme): Almac Classic, Classic Dark, Pastel, Midnight, Horror, Gaming, Game Boy, Terminal and Synthwave.
- **Almac branding:** its own name, icon, settings folder (`~/.almac-code`), URL scheme (`almac-code://`) and update feed, so it installs next to VS Code and RSCode without sharing their settings.
- Coming from Almac Coderuster: a live view of what Claude Code reads, edits and runs, a Cloud & IaC panel, and built-in Excel, Word and draw.io editors.

## Performance

RSCode, the base of Almac Code, opens the VS Code source in about half a second and peaks at a fraction of VS Code's memory; the method, raw samples and tool are in [port/results/benchmark.md](port/results/benchmark.md) and `port/tools/perf/bench`. These are RSCode's own measurements: Almac Code has not been benchmarked on its own yet.

## Coverage

<!-- coverage:start -->
![659 of 683 items done. 419 of the 442 parts of VS Code 1.151.0 the port covers match upstream 1:1.](port/assets/coverage.svg)

The [ledger](port/ledger.md) tracks 442 parts and 241 milestone tasks. 1 work item is still open: 1 for Windows. A part matches VS Code 1:1 when upstream tests or a named check against VS Code pass. The count excludes 156 parts left out by design.

<details><summary>23 parts with open gaps · Area and milestone details</summary>

Each part counts once, even when several issues describe its gaps.

- `workbench/contrib/webview` · 9 gaps · [#595](https://github.com/rokartur/rscode/issues/595), [#444](https://github.com/rokartur/rscode/issues/444), [#414](https://github.com/rokartur/rscode/issues/414), [#402](https://github.com/rokartur/rscode/issues/402), [#864](https://github.com/rokartur/rscode/issues/864), [#366](https://github.com/rokartur/rscode/issues/366)
- `editor/browser` · 5 gaps · [#526](https://github.com/rokartur/rscode/issues/526), [#477](https://github.com/rokartur/rscode/issues/477), [#455](https://github.com/rokartur/rscode/issues/455), [#421](https://github.com/rokartur/rscode/issues/421), [#420](https://github.com/rokartur/rscode/issues/420)
- `workbench/contrib/codeEditor` · 2 gaps · [#370](https://github.com/rokartur/rscode/issues/370), [#326](https://github.com/rokartur/rscode/issues/326)
- `workbench/contrib/scm` · 2 gaps
- `workbench/contrib/terminal` · 2 gaps · [#897](https://github.com/rokartur/rscode/issues/897)
- `workbench/parts/editor` · 2 gaps · [#601](https://github.com/rokartur/rscode/issues/601)
- `workbench/parts/titlebar` · 2 gaps · [#282](https://github.com/rokartur/rscode/issues/282), [#564](https://github.com/rokartur/rscode/issues/564)
- `workbench/services/views` · 2 gaps · [#464](https://github.com/rokartur/rscode/issues/464), [#634](https://github.com/rokartur/rscode/issues/634)
- `extension/typescript-language-features` · 1 gap · [#422](https://github.com/rokartur/rscode/issues/422)
- `mainthread/MainThreadTextEditors` · 1 gap · [#601](https://github.com/rokartur/rscode/issues/601)
- `mainthread/MainThreadTreeViews` · 1 gap · [#241](https://github.com/rokartur/rscode/issues/241)
- `platform/dialogs` · 1 gap · [#394](https://github.com/rokartur/rscode/issues/394)
- `platform/environment` · 1 gap · [#352](https://github.com/rokartur/rscode/issues/352)
- `platform/files` · 1 gap · [#301](https://github.com/rokartur/rscode/issues/301)
- `platform/window` · 1 gap · [#393](https://github.com/rokartur/rscode/issues/393)
- `seam/bun-runtime` · 1 gap · [#226](https://github.com/rokartur/rscode/issues/226)
- `workbench/contrib/markers` · 1 gap · [#451](https://github.com/rokartur/rscode/issues/451)
- `workbench/contrib/testing` · 1 gap · [#466](https://github.com/rokartur/rscode/issues/466)
- `workbench/parts/views` · 1 gap · [#452](https://github.com/rokartur/rscode/issues/452)
- `workbench/services/contextmenu` · 1 gap · [#716](https://github.com/rokartur/rscode/issues/716)
- `workbench/services/history` · 1 gap · [#173](https://github.com/rokartur/rscode/issues/173)
- `workbench/services/storage` · 1 gap · [#240](https://github.com/rokartur/rscode/issues/240)
- `workbench/services/textfile` · 1 gap · [#719](https://github.com/rokartur/rscode/issues/719)

**Parts by area**

- Built-in extensions: languages, themes, Git, Markdown, npm · 89 verified, 1 with gaps, 6 left out
- Workbench features: debug, Git, terminal, search, settings, extensions view · 67 verified, 6 with gaps, 34 left out
- Platform services: files, configuration, keybindings, windows, updates · 65 verified, 4 with gaps, 43 left out
- Workbench services: editors, views, layout, themes, storage · 62 verified, 5 with gaps, 30 left out
- Extension API: the calls extensions make into the editor · 57 verified, 2 with gaps, 31 left out
- Editor features: find, folding, suggest, hover, multi-cursor · 57 verified, 0 with gaps, 3 left out
- Window parts: title bar, activity bar, side bar, panel, status bar · 9 verified, 3 with gaps, 2 left out
- Extension host: runs unmodified VS Code extensions · 6 verified, 1 with gaps, 0 left out
- Whole-app checks: look, memory, no telemetry, Open VSX gallery · 5 verified, 0 with gaps, 0 left out
- Text editor core: model, view, cursor · 1 verified, 1 with gaps, 2 left out
- Port-only features: settings import from VS Code · 1 verified, 0 with gaps, 0 left out
- Base library · 0 verified, 0 with gaps, 5 left out

**Milestone tasks**

- M24 Windows · 36 of 37 done
- M23 Linux · 39 of 39 done
- M21 uplift · 54 of 54 done
- M29 uplift · 72 of 72 done
- M33 uplift · 39 of 39 done

</details>
<!-- coverage:end -->

Left out on purpose: AI features, Microsoft services, telemetry, remote and tunnels, by decision ([port/notes.md](port/notes.md)), and upstream's test infrastructure and the Electron process, IPC and DOM layers the native app replaces.

## Translation

<!-- translation:start -->
![RSCode checks the language pack at 7233 of 7739 detected UI sites.](port/assets/translation.svg)

A command in the palette and the same command in a menu count separately. Of 5623 distinct English messages, 5439 have at least one lookup. A pack entry can keep the English wording.

<details><summary>Language packs and counting method</summary>

The [offline inventory](port/tools/translation/readme-translation.ts) compares the core UI with VS Code 1.151.0. It skips extension text and parts marked removed or inapplicable. It flags 506 possible missing lookups and excludes 2158 unmatched strings pending review. Run `bun port/tools/translation/readme-translation.ts --inventory` to see each use.

- 中文(繁體) (`zh-tw`, v1.148.0) · 7141 of 7233 sites
- 中文(简体) (`zh-cn`, v1.148.0) · 7141 of 7233 sites
- 日本語 (`ja`, v1.148.0) · 7141 of 7233 sites
- 한국어 (`ko`, v1.148.0) · 7141 of 7233 sites
- Deutsch (`de`, v1.148.0) · 7141 of 7233 sites
- français (`fr`, v1.148.0) · 7141 of 7233 sites
- español (`es`, v1.148.0) · 7141 of 7233 sites
- русский (`ru`, v1.148.0) · 7141 of 7233 sites
- italiano (`it`, v1.148.0) · 7141 of 7233 sites
- português (Brasil) (`pt-br`, v1.148.0) · 7141 of 7233 sites
- Türkçe (`tr`, v1.148.0) · 7141 of 7233 sites
- čeština (`cs`, v1.148.0) · 7141 of 7233 sites
- polski (`pl`, v1.148.0) · 7141 of 7233 sites
- Bahasa Indonesia (`id`, v1.0.0) · 7233 of 7233 sites
- norsk bokmål (`nb`, v1.0.0) · 7233 of 7233 sites
- Tiếng Việt (`vi`, v1.0.0) · 7233 of 7233 sites

</details>
<!-- translation:end -->

## Download

macOS builds are on [GitHub Releases](https://github.com/Alianama/coderuster/releases). They are not signed by Apple yet: after unzipping, allow the app once with `xattr -dr com.apple.quarantine "/Applications/Almac Code.app"`, or right-click › Open.

## Build

Almac Code implements the VS Code 1.151.0 workbench, editor and services in Rust with [GPUI](https://www.gpui.rs). Extensions run unchanged in VS Code’s extension host on Bun. The default gallery is Open VSX, and you can add other galleries as stores.

This repository contains the port. The build reads the original VS Code source from a separate checkout.

Rust (stable) with [cargo-gc](https://cargo-gc.leostera.dev) 0.2.0, [Bun](https://bun.sh) 1.4.5, Node.js 24 and [Zig](https://ziglang.org) 0.17 (it builds the terminal's libghostty-vt):

```sh
git clone --branch 1.151.0 --depth 1 https://github.com/microsoft/vscode upstream
(cd upstream && npx -y pnpm@12.26.0 install && npx -y pnpm@12.26.0 run compile)
cargo install cargo-gc --version 0.2.0 --locked
bun port/tools/build/build-exthost
(cd native && cargo gc build --release -p app)
native/target/release/almac-code
```

[CI](.github/workflows/ci.yml) runs the ledger, README coverage and license checks, and `cargo test --workspace` on macOS arm64 and Linux x64 and arm64, on every push to main and pull request. Windows runs by hand in [windows.yml](.github/workflows/windows.yml) while it is paused.

`port/tools/macos/package-app` (macOS) and `port/tools/linux/package-linux` make the release app. How the work is tracked and checked: [CONTRIBUTING.md](CONTRIBUTING.md). Security issues: [SECURITY.md](SECURITY.md). Community rules: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## License

[Apache-2.0](LICENSE.txt). Almac Code by Alianama, based on RSCode by Artur Rok, derived from VS Code by Microsoft, whose MIT notice [NOTICE.txt](NOTICE.txt) keeps. The Almac themes are MIT. Third-party notices: VS Code's `ThirdPartyNotices.txt` in `upstream/`, which the packaged app ships with the licenses of the packages it adds.

<sub>Not affiliated with Microsoft or with RSCode. Visual Studio Code is a trademark of Microsoft.</sub>
