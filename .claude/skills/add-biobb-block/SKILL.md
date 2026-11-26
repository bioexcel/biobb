---
name: add-biobb-block
description: Add a new building block (module) to any biobb package - biobb_pdb_tools, biobb_amber, biobb_analysis, biobb_chemistry, biobb_gromacs, biobb_structure_utils, biobb_vs, biobb_mem, etc. Covers the module docstring contract, conf.yml, unit test, registration, and regenerating JSON schemas / configs / command_line.md / adapters with utils_biobb. Use when asked to implement a module, wrap a new tool as a biobb, or add a block to a biobb package.
---

# Add a building block to a biobb package

Only three things are hand-written: **the module, its `conf.yml` entry, and its unit test**.
JSON schemas, config files and `command_line.md` are *generated* from the module docstring
by `utils_biobb` — never hand-maintain them if the generators can be run.

Layout (`biobb_<pkg>/biobb_<pkg>/`): `<block>/` module folders, `json_schemas/`,
`docs/source/`, `test/{conf.yml,data/,data/config/,reference/,unitests/}`.

## 1. Write the module

Copy the closest existing module **in the same package** and rename — sibling modules
encode that package's conventions (quote style, staging, container support). Fall back to
`biobb_template/biobb_template/template/template.py`, which is the annotated reference.

`biobb_<pkg>/biobb_<pkg>/<block>/<tool_name>.py`:

- Class `ToolName(BiobbObject)`. The module ends with `tool_name = launcher(ToolName)` (import
  `launcher` with `BiobbObject` from `biobb_common.generic.biobb_object`): the launcher function, with
  the signature and docstring of the class, so keep the `__init__` arguments typed. Then
  `if __name__ == "__main__": ToolName.main()`, the command line, whose `-h` text is the title and
  description lines of the docstring. Short flags other than `-i`/`-o`: class attribute
  `custom_flags = {"output_trj_path": "-t"}`.
- `__init__(self, <files>, properties: Optional[dict] = None, **kwargs)`: its first statement is
  `super().__init__(**locals())`, which builds `self.io_dict` from the arguments documented as
  input/output and sets one attribute per documented property with the default of the docstring
  (`self.<property>`, also `binary_path`; biobb_common 5.4.0). So the docstring default must be the
  real one, as a Python literal (`("gmx")`, `(None)`, `([1, 2])`; `(gmx)` raises a ValueError).
  After it, only what is specific to the block: values computed from the properties
  (`self.maxwarn = str(self.maxwarn)`), an argument kept out of the io_dict
  (`self.input_top_zip_path = self.io_dict["in"].pop("input_top_zip_path")`), undocumented
  properties (`self.properties.get(...)`, with the global properties). No
  `properties = properties or {}`, `locals_var_dict`, io_dict literal, `properties.get()` of
  documented properties or `self.properties = properties`. A block with nothing specific keeps the
  signature and that call. No checks here: `launch()` calls `check_properties()` and
  `check_arguments()` (unknown properties, input files, output folders) with the logs open.
- `run(self) -> None`, with no decorator: build `self.cmd` as a list from `self.stage_io_dict["in"][...]`
  and `self.stage_io_dict["out"][...]` → `run_biobb()`, and add the temporary files of the block to
  `self.tmp_files`. It returns nothing: `run_biobb()` sets `self.return_code`, and a block that
  fails without a command sets it (`self.return_code = 1; return`).
- The command runs in the sandbox (in a container, in `container_volume_path`, where the sandbox
  is mounted) and `self.stage_io_dict` gives the staged files by name: no `cd`, `PurePath(...).name`,
  `os.chdir()` or volume paths in a block. A tool that resolves its paths from the folder it runs
  in (ie: HADDOCK3, CP2K) runs in a folder of the sandbox with `self.run_biobb(cwd=host_folder)`.
  Files that the tool writes in its working folder end up in the sandbox: read them from
  `self.stage_io_dict["unique_dir"]`, and do not add them to `self.tmp_files` by name.
- Never define `launch()`, import `launchlogger`, call `check_restart()`, `stage_files()`,
  `copy_to_host()`, `remove_tmp_files()` or the final `check_arguments()` in `run()`, nor return
  a value from `run()` (changed in biobb_common 5.4.0). `BiobbObject.launch()` is final:
  it opens the logs, calls `check_properties()` → `check_arguments()` → `check_restart()`
  (returns 0 if skipped) → `prepare()` → `stage_files()` → `run()` → `copy_to_host()` →
  `remove_tmp_files()` → `check_arguments(output_files_created=True,
  raise_exception=False)`, also after an early `return`, records the provenance, closes the logs
  and returns `self.return_code`. If a step raises, nothing is copied nor
  removed: the sandbox is kept for debugging and listed in the log.
- Python code of `run()` that reads or writes the staged files (ie: zip the topology, fix an
  output) uses `self.sandbox_file("<argument>")`, their path on the host: the paths of
  `self.stage_io_dict` are the ones of the command, relative to the sandbox. Outputs written
  there are copied to the host by `launch()`; never write `self.io_dict["out"]` paths directly.
- Temporary files and folders: `self.create_tmp_file(extension)` and `self.create_tmp_dir()` (`log=True` logs it)
  (in the sandbox, or in `sandbox_path` before the staging and in blocks without sandbox;
  removed by `launch()`), never `fu.create_unique_dir()` in the cwd. A file of the sandbox
  that the command reads (ie: an instructions file) goes to the command as
  `self.staged_path(host_path)`, the path the command uses.
- Optional `prepare(self)`, called before the files are staged:
  - check the values of the properties (not the paths: `check_arguments()` already checks
    that the inputs and the directories of the outputs exist and warns about extensions
    that are not in the docstring; no list of formats in `common.py`);
  - create files that must be staged with the inputs and add them to `self.io_dict["in"]`
    (ie: `self.io_dict["in"]["stdin_file_path"] = fu.create_stdin_file(...)`).
- A block that does not use the sandbox (ie: pure Python) defines an empty `stage_files()`.
- A method that logs outside `run()` (ie: called by `__init__`) does it inside
  `with self.open_logs():`.
- Log each decision with `fu.log(msg, self.out_log, self.global_log)`.

### The docstring is the contract

The generators parse it, so the format is not cosmetic (full spec:
`utils_biobb/utils_biobb/json/README.md`):

```
| biobb_<pkg> ToolName
| Short description. Mandatory, single line, prefixed by a pipe.
| Long description. Optional.

Args:
    input_file_path (str): Description. File type: input. `Sample file <raw.githubusercontent URL>`_. Accepted formats: pdb (edam:format_1476).
    output_file_path (str) (Optional): Description. File type: output. `Sample file <...>`_. Accepted formats: zip (edam:format_3987).
    properties (dic):
        * **prop** (*str*) - ("default") [1~10|1] Description. Values: a (meaning), b (meaning).
        * **binary_path** (*str*) - ("exe") Path to the exe executable binary.
        * **remove_tmp** (*bool*) - (True) [WF property] Remove temporal files.
        * **restart** (*bool*) - (False) [WF property] Do not execute if output files exist.

Examples:  (plain Python call, `properties=prop`)
Info:      (wrapped_software: name/version/license; ontology: EDAM)
```

Rules that break generation if ignored: `File type: input|output` on every file argument;
`Accepted formats:` with an `edam:format_XXXX` per format; `(Optional)` right after the
type for optional args; property defaults in parentheses; `[WF property]` for workflow
properties. Sample-file URLs point at files that really exist in the repo
(`.../master/biobb_<pkg>/test/data/<block>/<input>` and `.../test/reference/<block>/<ref>`) —
prefer reusing an existing test file over adding a renamed duplicate.

Docstring lines are long by design; do not reflow them for E501.

## 2. Register it

- `biobb_<pkg>/biobb_<pkg>/<block>/__init__.py` — add the module to `__all__`
  (the generators only see modules listed here).
- `setup.py` — `"<tool_name> = biobb_<pkg>.<block>.<tool_name>:ToolName.main",` in `console_scripts`
  (some packages prefix the script name, follow the neighbours).
- `biobb_<pkg>/biobb_<pkg>/docs/source/<block>.rst` — `automodule` section, alphabetical.
- `biobb_<pkg>/biobb_<pkg>/json_schemas/biobb_<pkg>.json` — add the block entry
  (`block`, `tool`, `desc`, `exec`, `docs` readthedocs anchor, `"rest": true`); the
  generators leave this file alone.

## 3. Test data and unit test

- Input under `test/data/<block>/`, reference output under `test/reference/<block>/`.
  Generate the reference by running the real tool — never hand-write it.
- `test/conf.yml`: block keyed by the exec/function name, with `paths`
  (`input_...`, `output_...`, `ref_output_...` using `file:test_data_dir/...` and
  `file:test_reference_dir/...`) and `properties`. This drives both the test and the
  generated config files, so put the property values you want documented here.
- `test/unitests/test_<block>/test_<tool_name>.py`: `fx.test_setup(self, '<tool_name>')`,
  then assert `fx.not_empty(...)`, `fx.equal(output, ref)`, `fx.exe_success(returncode)`.

## 4. Regenerate the derived files

From `utils_biobb/utils_biobb` (needs the package's conda env active, plus
`PYTHONPATH` including the `utils_biobb` repo root):

```bash
python3 json/json_generator.py -p biobb_<pkg> -o /path/to/biobb_<pkg>/biobb_<pkg>/
python3 json/json_validator.py -p biobb_<pkg> -i /path/to/biobb_<pkg>/biobb_<pkg>/json_schemas/ -s json/schema/master_schema.json
python3 configs/configs_generator.py -i /path/to/biobb_<pkg>/biobb_<pkg>/test/conf.yml -o /path/to/biobb_<pkg>/biobb_<pkg>/test/data/config/
python3 command_line/command_line_doc_generator.py -j /path/to/biobb_<pkg>/biobb_<pkg>/json_schemas/ -c /path/to/biobb_<pkg>/biobb_<pkg>/test/data/config/ -b biobb_<pkg> -o /path/to/biobb_<pkg>/biobb_<pkg>/docs/source/command_line.md
```

`utils_biobb/utils_biobb/all.sh [biobb_<pkg>]` runs the whole chain (JSON → configs →
command_line.md → CWL/PyCOMPSs/Horus/Galaxy adapters into `biobb_adapters`); its variables
must point at the local repo paths. Adapters live in `biobb_adapters` and are only needed
when that repo is being updated too.

If a generator can't be run (missing env), hand-write the JSON schema, both config files
and the `command_line.md` section by copying a sibling block's output verbatim, and say
so — the next generator run must produce the same content.

Changelog: one concise bullet under `## [Unreleased]` / `### Added` in
`docs/source/change_log.md`, e.g. ``- New `tool` building block: <one line>.`` Leave
released sections in their existing style.

## 5. Verify

The wrapped binary and `pytest` are often absent from the default python. Find an env with
both the binary and `biobb_common`:

```bash
ls ~/miniforge3/envs/*/bin/<binary>
```

Run the test with that env's `bin` prepended to `PATH` — the block shells out to the
binary, so `PATH` matters, not just the interpreter. Without `pytest`, drive the test class
from a scratch script: instantiate it, call `setup_class`, the test method, `teardown_class`.
A pass logs an `RMS:` near zero against the reference. Also sanity-check the CLI:

```bash
python -m biobb_<pkg>.<block>.<tool_name> -h
```
