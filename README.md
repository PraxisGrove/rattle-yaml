# rattle-yaml

**YAML 1.2 Core Schema** parser and deterministic block emitter written in pure Rattle (`x86_64-linux`, Bazel `9.3.1`).

## Features

- **Block & Flow Collections**: Indentation-scoped block mappings, block sequences (including inline `- key: value` compact mappings), flow `[...]` sequences, and flow `{...}` mappings.
- **Multiline Block Scalars**: Literal (`|`, `|-`) and folded (`>`, `>-`) scalars.
- **YAML 1.2 Core Schema Types**: `null`/`~`, booleans, decimal/`0x`/`0o` integers, floats (`.inf`, `-.inf`, `.nan`), and single/double-quoted strings.
