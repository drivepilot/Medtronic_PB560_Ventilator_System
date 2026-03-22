# CLAUDE.md — Medtronic PB560 Ventilator System

This file provides guidance for AI assistants working in this repository.

## Repository Overview

This repository contains **build infrastructure and automation scripts** for the Medtronic PB560 (LEGENDAIR_XL2) ventilator firmware project. It does **not** contain the actual C firmware source code or unit test files — those reside in separate project directories on the developer's workstation.

**Supported ventilator platforms:**
| CLI Argument | Internal Name | Product |
|---|---|---|
| `PB520` | `LEGENDAIR_S2` | Puritan Bennett 520 |
| `PB540` | `LEGENDAIR_US` | Puritan Bennett 540 |
| `PB560` | `LEGENDAIR_XL2` | Puritan Bennett 560 |

## Repository Structure

```
Medtronic_PB560_Ventilator_System/
├── README.md                          # Minimal project title
├── CLAUDE.md                          # This file
├── .github/
│   └── workflows/
│       └── blank.yml                  # GitHub Actions CI (placeholder template)
└── scripts/
    ├── auto_tu.py                     # Main test automation script (Python 2.x, 553 lines)
    ├── post_build.bat                 # Post-build CRC+MD5 orchestration (Windows)
    ├── update_crc_al.bat              # CRC checksum update for firmware .hex files
    ├── generate_md5_al.bat            # MD5 digital signature generation for .hex files
    ├── readme.txt                     # French note about --gen-bad-crc testing option
    ├── auto_tu_templates/             # HTML report templates
    │   ├── tu_header.html             # Unit test report header
    │   ├── tu_footer.html             # Unit test report footer
    │   ├── metrics_header.html        # Code metrics report header
    │   └── metrics_footer.html        # Code metrics report footer
    ├── BIN2HEX.EXE                    # Binary-to-Intel-hex converter (MS-DOS)
    ├── HEX2BIN.EXE                    # Intel-hex-to-binary converter (MS-DOS)
    ├── md5sum.exe                     # MD5 checksum utility (Windows)
    └── updatecrcal.exe                # CRC update tool (Windows, 2.1 MB)
```

## Key Script: `scripts/auto_tu.py`

The main automation script that drives unit testing and code metrics for embedded C firmware.

### Purpose
- Runs `.ptu` (Rational TestRealTime) unit test files against instrumented C source code
- Measures code coverage (Function, Statement, Decision, MC/DC)
- Calculates code complexity metrics (V(g), nesting depth, cyclomatic complexity, LOC)
- Produces HTML reports for test results and code metrics

### Usage
```
python auto_tu.py --project <PB520|PB540|PB560> [options]
```

### Key Functions
| Function | Description |
|---|---|
| `run_tu()` | Top-level entry: runs all tests and generates reports |
| `instrument_and_compile()` | Preprocesses C with MinGW GCC, fixes line numbers, instruments with Rational tools, compiles with TASKING |
| `convert_ptu()` | Converts `.ptu` test files to C source |
| `linker()` | Links instrumented test and source objects |
| `run_program()` | Executes test binary on TASKING simulator |
| `generate_reports()` | Generates coverage HTML reports via `attolpostpro` |
| `format_tu_result()` | Renders HTML test result report using `auto_tu_templates/` |
| `run_metrics()` | Computes complexity metrics using Rational tools |
| `format_metrics_result()` | Renders HTML metrics report |

### Dependencies (Windows-only, external tools)
- **Rational Software TestRealTime** — instrumentation, coverage, metrics (`attolcc1`, `attolcov`, `attolpostpro`, `fixlines`, `attolpreproalT`)
- **TASKING compiler** — embedded C cross-compiler and simulator for target architecture
- **MinGW GCC** — used for C preprocessing step only
- Paths are resolved at runtime via Windows Registry lookups (`_winreg`)

### Test File Convention
- Unit tests are `.ptu` files stored in a `tu/` subdirectory of the project
- The script discovers all `.ptu` files automatically
- Each `.ptu` maps to a C source file under `src/` (same base name)

## Post-Build Scripts (Windows Batch)

These scripts run after firmware compilation to ensure firmware integrity:

### `post_build.bat`
Orchestrates the two-step post-build process:
1. Calls `update_crc_al.bat` to embed CRC into the hex file
2. Calls `generate_md5_al.bat` to create an MD5 signature file

### `update_crc_al.bat`
- Runs `updatecrcal.exe` on the firmware `.hex` file
- Writes a CRC value at address `0x0000FFFF`
- Add `--gen-bad-crc` flag to intentionally corrupt the CRC (for testing power board behavior)

### `generate_md5_al.bat`
- Runs `md5sum.exe` on the firmware `.hex` file
- Produces a `.md5` signature file alongside the hex

## Development Environment Requirements

This project is **Windows-only** due to:
- Windows batch scripts (`.bat`)
- Windows PE executables (`.exe`)
- Python `_winreg` module for registry access
- TASKING embedded compiler (Windows build)
- Rational TestRealTime (Windows installation)

**Python version**: The script uses Python 2.x syntax (`_winreg`, `optparse`, old-style `except`). It will not run on Python 3 without porting.

## Code Conventions

- **Language**: Python 2.x (legacy — do not upgrade to Python 3 without full regression testing)
- **Style**: Procedural Python with functions, no classes
- **Path handling**: Uses `os.path.join()` and Windows-style path separators
- **Error handling**: Old-style `except ExceptionType, variable:` syntax
- **Report output**: HTML files generated via string templating with placeholder tags (e.g., `<rev_info>`, `<pass_fail_criteria>`, `<code_coverage>`)

## Coverage Standard

MC/DC (Modified Condition/Decision Coverage) is required — this is the DO-178B/C standard mandated for safety-critical medical device firmware. The `auto_tu.py` script is specifically designed to produce MC/DC coverage evidence.

## CI/CD

`.github/workflows/blank.yml` is a placeholder GitHub Actions workflow that only runs `echo "Hello, world!"`. It triggers on push/PR to `master` but performs no real validation. The actual testing must be run locally on a Windows machine with the required commercial tools installed.

## Branching Convention

- Main branch: `master`
- Feature/AI branches: `claude/<description>-<id>` (e.g., `claude/add-claude-documentation-2fBgj`)

## What Is NOT in This Repository

- Firmware C source code (`.c`, `.h` files)
- Unit test files (`.ptu` files)
- Compiled firmware (`.hex`, `.bin`, `.elf`)
- TASKING compiler or Rational TestRealTime installations
- Project-specific configuration files for specific ventilator builds
