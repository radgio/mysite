---
title: ManualeOllamaInLocale
date: 2026-12-20T18:56:00.000+01:00
cover:
  hiddenInList: false
draft: false
categories:
  - Manuali
tags:
  - Ollama
---
# Vademecum Verify Runner — Progetti `.json` e Prompt `.md`

Guida rapida per creare e manutenere in autonomia un progetto (`projects/<id>.json`) e il relativo prompt (`prompts/<id>.md`) senza incappare negli errori di validazione di `project_verifier.py`.

## 1. Convenzione dei nomi e auto-link
- Usa lo stesso `<id>` per progetto, prompt e cartelle di lavoro:
  - `projects/<id>.json`
  - `prompts/<id>.md`
  - `workspaces/<id>/`, `_build/<id>/`, `runs/<id>/`
- La dashboard collega automaticamente `<id>.json` a `<id>.md` tramite il nome base.

## 2. Struttura minima di `projects/<id>.json`
Campi richiesti dalla validazione attuale:
- **Identita**: `id`, `name`, `kind` (`"python"` o `"esp32"`), `mode` (`"overwrite"`), `default_model` (es. `"gemma3:12b"`), `entry_file`.
- **`workspace`**: `root`, `entry_file`, `source_dir`, `build_dir`, `runs_dir`.
- **`ollama`**: `base_url` (`"http://127.0.0.1:11434"`) e `model`.
- **`pipeline`**: `max_attempts`, `strip_markdown_fences`, `strip_fences`, `static_gates`, `verify_command`.
- **`command`**: `executable`, `args`, `verify_argv` (lista non vuota), `cwd`.

### Esempio Python (`py_calc.json`)
```json
{
"id": "py_calc",
"name": "py_calc",
"kind": "python",
"mode": "overwrite",
"default_model": "gemma3:12b",
"entry_file": "D:/verify_runner/workspaces/py_calc/calc.py",
"workspace": {
"root": "D:/verify_runner/workspaces/py_calc",
"entry_file": "D:/verify_runner/workspaces/py_calc/calc.py",
"source_dir": "D:/verify_runner/workspaces/py_calc",
"build_dir": "D:/verify_runner/_build/py_calc",
"runs_dir": "D:/verify_runner/runs/py_calc"
},
"ollama": {
"base_url": "http://127.0.0.1:11434",
"model": "gemma3:12b"
},
"pipeline": {
"max_attempts": 4,
"strip_markdown_fences": true,
"strip_fences": true,
"static_gates": [
{
"name": "no_eval_exec",
"type": "regex_must_not_contain",
"pattern": "\b(eval|exec)\s*\(",
"message": "Vietato usare eval() o exec()"
},
{
"name": "has_clamp_percent",
"type": "regex_must_contain",
"pattern": "def\s+clamp_percent\s*\(",
"message": "Manca la funzione clamp_percent"
}
],
"verify_command": [
"python",
"-m",
"pytest",
"-q",
"D:/verify_runner/workspaces/py_calc/tests"
]
},
"command": {
"executable": "python",
"args": ["-m", "pytest", "-q", "D:/verify_runner/workspaces/py_calc/tests"],
"verify_argv": [
"python",
"-m",
"pytest",
"-q",
"D:/verify_runner/workspaces/py_calc/tests"
],
"cwd": "D:/verify_runner/workspaces/py_calc"
}
}
```

## 3. Regole per i `static_gates`
- Non riciclare mai i gate di `esp32_relay.json` su un progetto Python (o viceversa).
- Usa `regex_must_contain` per simboli obbligatori e `regex_must_not_contain` per costrutti vietati.

## 4. Come scrivere un buon `prompts/<id>.md`
- Specifica il file di output e il vincolo di restituire solo il codice completo senza testo extra.
- Elenca firme, tipi, valori di ritorno e casi limite (`ValueError`, `NaN`/`inf`, range).
- Mantieni i nomi richiesti allineati sia ai `static_gates` sia ai test.

## 5. Checklist prima del run reale
1. Esegui `--dry-run` e verifica `gates_ok=True`.
2. Controlla `runs/<id>/runs.jsonl` per confermare che `pytest` o il build giri davvero.
3. Lancia il run reale con `gemma3:12b` e verifica `build_ok=True` ed `exit_code=0`.
