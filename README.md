# seaslide — design documents, code and empty databases of the submarine landslide simulator (Volume XXIV)

The **design documents, source code and empty databases** of `seaslide`, the submarine landslide and turbidity current simulator (Python, CPU and NVIDIA GPU with Numba) and its Windows window app (Flutter) built in Volume XXIV of *Toward a Million Lines* — *LLM で 100 万行のソフトウェア開発 XXIV — 海底地すべりと混濁流のシミュレータをつくる* (building a submarine landslide and turbidity current simulator; the book is a separate item, not included here).

The simulator computes a submarine landslide as coupled depth-averaged 2-D layers: a slide body that runs down the slope and scours the slope mud, a turbidity current that takes in sea water, dilutes and grows out of the slide body, and a multi-class sea-floor stratigraphy where the grains deposit. It gives the scour depth and the mass passed to the current, the grain-size sorting of the deposit (thickness per class, median grain size φ50, stratigraphic columns, a grading index) and a tsunami source (a static equivalent initial displacement). A 2.5-D multi-layer model and a 3-D material point method (MPM) can be selected. The same kernels run on the CPU of a notebook PC and on the CUDA GPU of a desktop machine, where a batch EXE runs bundles of jobs unattended. It writes 2-D and 3-D animations (GIF, MP4 when ffmpeg is present, HTML viewers) and figures.

The distribution is split into four ZIP files, attached to the [Releases](../../releases) page (they are not stored in the repository's files).

| ZIP | Contents |
|:---|:---|
| **`seaslide.zip`** (this package) | Design documents (Japanese `docs/` and the English set `docs_en/`), code (the simulator, its English-display copy, and the window app), an example case file, and empty databases |
| `seaslide_exe.zip` | The ready-built Windows EXE of the window app (**screens in Japanese**), with the simulator it runs and a small-example launcher |
| `seaslide_exe_en.zip` | The same EXE package, with **English** screens and the simulator with English display strings |
| `seaslide_animations.zip` | Animations (MP4 only, no GIF) of typical calculations of the book (verification runs of Chapter 10: slide to turbidity current, slope scour, slope and canyon, axisymmetric spreading, dam break), with interactive 3-D viewers (HTML) |

**There is no APK** (the Volume XXIV app is a Windows desktop app only).
**The window holds no simulation of its own.** Every button runs a command of the Python simulator `seaslide` and reads the result files it writes.

## What is in here

| Path | Contents |
|:---|:---|
| `docs/` | All design documents (DD), levels L1 through L4 (538 files: 1 L1, 22 L2, 116 L3, 399 L4), named `DD-L<level>-seaslide-<subject>.md`. **The design documents are the source of the code** |
| `docs_en/` | The same set as `docs/` for readers of English (538 files, same names): **the 139 files of levels L1 through L3 are translated into English**; **the 399 L4 files are the Japanese originals, identical to `docs/`**, so that the set is complete (the Japanese L4 is the source) |
| `src/seaslide/` | The simulator (Python; 398 `.py` files and the viewer templates in `output/templates/`): `grid`, `kernel_cpu`, `kernel_cuda`, `slide`, `current`, `exchange`, `sediment`, `bedstrat`, `seafloor`, `physics_scalar`, `layers`, `mpm`, `extension`, `simulation`, `output`, `case`, `fetch`, `command`, `job`, `batch`, `device`, `analytic` |
| `src_en/src/seaslide/` | **The same simulator with the display strings in English**: progress and error messages, figure and animation labels (English by default), the 3-D viewer page, reports. Computed numbers are the same. `src_en/` is a complete project root of its own (give it as `SEASLIDE_ROOT`); `src_en/DISPLAY_STRINGS_seaslide.md` lists every replaced string. Comments and docstrings stay in Japanese |
| `requirements-spec.md` | The requirements specification (240 requirements, RF, in Japanese) |
| `cases/` | `grand_banks_1929.toml`: the example case file of the 1929 Grand Banks landslide (book Chapter 19). The box of the domain is left as 「要入力」 (input required): the calculation does not start until you set it and place the bathymetry data |
| `app/seaslide_flutter/` | The window app (Flutter): `lib/` (16 `.dart` files), `windows/` (the Windows runner), `pubspec.yaml` and others |
| `app/seaslide_run_link/` | The shared part (Dart; 11 files in `lib/`): the settings JSON, starting the Python command, reading progress lines and result files, the language choice, the job ZIP files, the verification progress |
| `app/launch/` | `seaslide_ja.cmd` and `seaslide_en.cmd`: start the built window app in Japanese or English |
| `ledger/db/schemas/` | The rules of the empty ledger (the dev_mgmt database): one JSON Schema per kind (78 files). **No registered rows** |
| `ledger/sandbox/` | The ledger sandbox (empty; only a `.keep` so the folder survives in the ZIP) |
| `pyproject.toml` | Package definition (name `seaslide`, dependencies; `pip install ".[gpu]"` adds numba-cuda) |
| `LICENSE`, `LICENSE-docs`, `NOTICE`, `VERSION.txt` | Licenses, the notice and the version |

## What is not in here

| | Why |
|:---|:---|
| **Data** (bathymetry such as GEBCO or JODC grids) | Large, and the terms are set by each provider. The simulator fetches or reads it on your machine (kind `fetch_data`; book Chapter 18) and records the source in `data/raw/PROVENANCE.md` |
| **Tests** (unit tests, tests generated from the design documents, the app's `test/`) | This package is limited to design documents and code. The tests can be made again from the behaviour declarations and test material in the design documents |
| **Calculation results** (run directories, animations, figures) | They can be made again with the simulator. Typical animations are in `seaslide_animations.zip` |
| **Ledger rows** (registered rows, copies of registered content, backups, logs) | They are the registration of the author's project, not yours. Only the empty rules (`schemas/`) are included |
| **Work records and tools** | Work done while writing the book and the code, not parts of the simulator |
| **Build outputs** (`build/`, `.dart_tool/`, `windows/flutter/ephemeral/`, `__pycache__/`, numba caches) | Reproducible |
| **The ready-built EXE** | Separate packages (`seaslide_exe.zip`, `seaslide_exe_en.zip`) |
| **ffmpeg** | Not redistributed. Without it, MP4 animations are skipped and GIF and HTML are still written |

## Where it starts

| Part | Entry point |
|:---|:---|
| **Simulator (what the window runs)** | `python -m seaslide.command.run_from_settings "<settings as a JSON text>"`, started in the folder `src/` (`src/seaslide/command/run_from_settings.py`). Kinds: `plane_slope`, `synthetic_canyon`, `real_bathymetry`, `sensitivity`, `mpm3d`, `fetch_data`, `make_job`, `import_result` |
| **Batch on the GPU desk** | `python -m seaslide.batch.batch_main`, started in a batch folder that holds `batch_config.json`, `jobs_in` and `jobs_out` (book Chapter 22, Appendix C); jobs are ZIPs made with kind `make_job` (the Job tab) |
| **Window app** | `app/seaslide_flutter/lib/main.dart` (window title 「海底地すべりシミュレータ」 / "Submarine Landslide Simulator"); four tabs: Settings, Run and results, Animation, Jobs |

A first try without data: in `src/`, run
`python -m seaslide.command.run_from_settings "{\"kind\": \"plane_slope\", \"device\": \"cpu\", \"cell_edge_length\": 500, \"hours\": 0.25}"`
(an idealized 3° slope; the first run also compiles the numba kernels, so it takes a few minutes). Results go to `src/runs/plane_slope`.

## Building the window app

Install the Flutter SDK (the distributed EXE was built with Flutter 3.47.1), then in `app/seaslide_flutter` run `flutter pub get` and `flutter build windows --release`. The app looks for the simulator through `SEASLIDE_ROOT` (the folder that holds `src/seaslide`) and for Python through `SEASLIDE_PYTHON` (else `python` on the PATH). Start it with `--lang en` for English screens.

## Results and limits

The book (Volume XXIV, edition 0.5) includes the results and a concluding chapter. **The 1929 Grand Banks event is not reproduced** (the front reaches 549 km at best against 670 km observed, and the result depends on the grid spacing). The computation off Miyagi uses a hypothetical slide mass; it is **not a forecast and not for judging the safety of any real slope**. What the verification confirms is only that the code solves the equations of the design documents as designed.

---

## License

- **The author holds the copyright.**
- **The code is under the GNU General Public License v3.0 or later (GPL-3.0-or-later).** The full text is [`LICENSE`](LICENSE). **If you modify it and distribute it, you must publish the source under the same GPL-3.0-or-later terms.**
- **The design documents and the text are under the Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0).** This covers `docs/`, `docs_en/`, the READMEs and the other written text of this repository, and the text of the matching book. See [`LICENSE-DOCS.md`](LICENSE-DOCS.md).
- **If you use them, say so.** State where it came from (the title of the book and the name of this repository) and keep the copyright notice. If you changed it, say that you changed it.
- **In this project the design documents are the source of the code.** When you publish something made from this code, **publish the design documents together with the code.**
- Third-party components (numpy, scipy, numba, matplotlib, pillow, numba-cuda; the Flutter engine inside the EXEs) remain under their own original licenses.
- Provided "as is", without warranty — as the GPL-3.0 text says.

## 著作権とライセンス

- **著作権は、著者にあります。**
- **コードは、GNU General Public License v3.0 以降（GPL-3.0-or-later）です。**全文は [`LICENSE`](LICENSE) です。**改変して配布するときは、同じ GPL-3.0 以降の条件で、ソースを公開する義務があります。**
- **設計書と文章は、Creative Commons 表示-継承 4.0 国際（CC BY-SA 4.0）です。**このリポジトリの `docs/`・`docs_en/`・README ほかの文章と、対応する本の文章が当たります。内容は [`LICENSE-DOCS.md`](LICENSE-DOCS.md) です。
- **使ったときは、使ったことを書いてください。**どこから使ったか（本の題名と、このリポジトリの名前）と、著作権の表示を、使った先に書いてください。直したときは、直したことも書いてください。
- **このプロジェクトでは、設計書がコードの源です。**コードを使って作ったものを公開するときは、**設計書も、コードと一緒に公開してください。**
- 第三者の部品（numpy・scipy・numba・matplotlib・pillow・numba-cuda、EXE の中の Flutter の engine）は、それぞれの元のライセンスのままです。
- 現状のまま（as is）提供します。保証はありません（GPL-3.0 の全文のとおりです）。
