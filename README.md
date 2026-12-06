# RoleForge

RoleForge is an in-development framework for independent, Role-specific languages in `.rfg` source files, powered by a Rust core and a Python delivery bridge.

## Installation

```bash
pip install roleforge-core
```
*(Imported in Python as `roleforge`.)*

## Core Concept & Usage

Roles interpret their own bodies and APIs. For example, with a Test Role loaded via Python:
```python
from roleforge import load
project = load("test.rfg")
project.test.hello()
```
The repository features sample implementations like the [Test Role](roleforge/python/roleforge/roles/Test/main.py) and a built-in [Tailscale Role](roleforge/python/roleforge/builtin_roles/Tailscale/README.md) for embedded `tsnet` nodes.

## Documentation & Repository Map

* **Documentation:** English and Hebrew guides are available under `docs/human/` covering setup, Role creation, and architectural rules (`IRON_RULES.md`).
* **Structure:** The project includes Rust source and bindings in `roleforge/src/`, Python runtime resources in `roleforge/python/roleforge/`, example projects in `external_test_project/`, and AI/prompt development logs in `docs/`.

### Building from Source

Build and reinstall a release wheel using Maturin:
```bash
maturin build --release
python -m pip install --force-reinstall target/wheels/<wheel-file>
```
See the [Stage 11 report](docs/ai/STAGE_11_IMPLEMENTATION.md) for further details.
