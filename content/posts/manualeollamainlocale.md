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

## 2. Struttura di `projects/<id>.json`

Non serve scriverla a mano: la genera la dashboard quando crei il progetto, e FQBN e
gate li ricava dal prompt (vedi §6). Campi richiesti dalla validazione:

- **Identita**: `id`, `name`, `kind` (`"arduino_cli"`, `"python"` o `"command"`).
- **`workspace`**: `root`, `entry_file`, `source_dir`, `build_dir`, `runs_dir`, `mode` (`"generate"` o `"patch_existing"`). Per `arduino_cli` l'`entry_file` deve essere `<id>.ino`.
- **`ollama`**: `base_url`, `use_json_schema` (tenerlo `false`, vedi §7), `options` (`num_ctx`, `num_predict`).
- **`pipeline`**: `max_attempts`, `strip_markdown_fences`, `static_gates`.
- **`arduino`** (solo `arduino_cli`): `fqbn`, `warnings`, `treat_warnings_as_errors`.
- **`command`** (solo `python`/`command`): `verify_argv`.

`default_model` non esiste piu': il modello si sceglie a ogni run dalla dashboard, che
non parte se non ne hai selezionato uno.

### Esempio reale (`esp32_c3_dht22.json`, ridotto)
```json
{
  "id": "esp32_c3_dht22",
  "kind": "arduino_cli",
  "workspace": {
    "entry_file": "esp32_c3_dht22.ino",
    "source_dir": "D:/verify_runner/workspaces/esp32_c3_dht22",
    "build_dir": "D:/verify_runner/_build/esp32_c3_dht22",
    "runs_dir": "D:/verify_runner/runs/esp32_c3_dht22",
    "mode": "generate"
  },
  "ollama": {
    "base_url": "http://127.0.0.1:11434",
    "use_json_schema": false,
    "options": { "temperature": 0.1, "num_ctx": 16384, "num_predict": 8192 }
  },
  "pipeline": {
    "max_attempts": 4,
    "strip_markdown_fences": true,
    "static_gates": [
      {
        "name": "dht22_type",
        "type": "regex_must_contain",
        "pattern": "\\bDHT22\\b",
        "message": "tipo del sensore dichiarato come DHT22"
      },
      {
        "name": "no_blocking_delay",
        "type": "regex_must_not_contain",
        "pattern": "^[ \\t]*delay\\s*\\(",
        "flags": ["MULTILINE"],
        "message": "nessuna chiamata bloccante delay() in tutto il file, setup() compreso"
      }
    ]
  },
  "arduino": { "fqbn": "esp32:esp32:esp32c3", "warnings": "all", "treat_warnings_as_errors": true }
}
```

## 3. Come si scrivono i `static_gates`

Il gate e' l'unico controllo che il modello riceve **prima** della compilazione, e il
suo messaggio e' anche l'unico posto dove puoi spiegargli cosa vuoi. Cinque regole,
tutte imparate da errori misurati:

1. **Un gate verifica il requisito, non un modo di scriverlo.** `Serial\.begin\s*\(\s*115200`
   boccia il codice che usa una costante `constexpr`, che e' lo stile che il prompt
   stesso chiede: si separa in due gate, la chiamata e il valore. `display\.begin\(`
   boccia chi chiama l'oggetto `oled` invece di `display`: si verifica
   `SSD1306_SWITCHCAPVCC`, che e' il requisito. Un gate che accetta una sola
   formulazione brucia tentativi su codice buono.
2. **La descrizione del gate finisce nel prompt, e insegna.** Il gate
   `rawliteral_assigned` ha fatto risparmiare tre tentativi su quattro solo perche' il
   suo messaggio dice *"senza il `=` il compilatore segnala la variabile come non
   dichiarata"*: il modello lo legge prima di scrivere, invece di scoprirlo da un
   errore che parla d'altro.
3. **Un divieto vale sempre, una presenza solo se ha un motivo.** Vietare `delay()` o
   la classe `String` ha senso in ogni progetto; pretendere `millis()` o `snprintf()`
   solo se il progetto ha qualcosa da temporizzare o da formattare. I gate di presenza
   si emettono dai requisiti del progetto, non dalle spunte globali.
4. **Una regola generale batte una specifica che non la nomina.** Se un vincolo dice
   "tutti i pin come `constexpr uint8_t`", una regola che per un singolo pin vuole
   `int8_t` viene ignorata: va scritta come eccezione esplicita ("per questo pin non
   vale la regola generale").
5. **Un requisito senza traccia e' prosa.** Se non sai scriverne un gate, dillo nel
   prompt come consiglio e non come obbligo: la pipeline non lo verifichera' mai.

## 4. Il catalogo dei dispositivi

In `mcu-prompt-builder/devices.py` un dispositivo porta con se' tre cose: **pin,
regole e gate**. I preset sono la base (obiettivo, connettivita') e i dispositivi si
aggiungono sopra.

- **I pin vengono dalla scheda, mai fissi.** Un dispositivo su bus (SPI, I2C) lascia il
  pin vuoto: si risolve dal `default_spi`/`default_i2c` della scheda scelta. I GPIO del
  DevKit classico non esistono su un ESP32-C3: un preset che li fissa produce codice
  sbagliato su ogni altra scheda.
- **I pin di un dispositivo libero li sceglie l'utente**, e la UI li valida contro
  `valid_pins`, `reserved_pins`, `input_only_pins` e `boot_warning_pins` della scheda.
- **Un dispositivo giustifica i suoi gate per il fatto di esserci**: se il progetto
  monta una SD, il montaggio va verificato, senza bisogno di nessuna spunta.
- **Le regole devono lasciare una traccia**, e conviene metterci i vizi della libreria:
  il DHT22 non regge letture piu' frequenti di 2 secondi, il costruttore
  `Adafruit_SSD1306` vuole il reset come `int8_t`.

## 5. Come scrivere un buon `prompts/<id>.md`

Non si scrive a mano: lo genera mcu-prompt-builder in modalita' "Prompt Verify Runner",
e contiene scheda, pin, vincoli, regole dei dispositivi e l'elenco dei gate. Quello che
decidi tu, nell'app:

- **l'obiettivo**, che deve descrivere comportamenti che lasciano una traccia nel
  sorgente: "stampa ogni 10 secondi" non e' verificabile, "usa `millis()` con confronto
  non bloccante" si';
- **la riga di output esatta**, quando il programma scrive qualcosa di formattato: da li'
  nasce un gate che pretende la format string carattere per carattere;
- **i dispositivi**, scegliendoli dal catalogo e indicando i pin di quelli liberi;
- **i vincoli** (niente `delay()`, niente classe `String`, gestione errori, watchdog).

## 6. Il flusso: dal prompt al run

Tre passi, e l'unica cosa da ricordare e' l'ordine.

1. **Nell'app**: scegli scheda, framework, preset, dispositivi, obiettivo e vincoli;
   **ID progetto** = l'id definitivo (minuscole, cifre, `_`); genera e **scarica** il `.md`.
2. **Salvalo** in `prompts/<id>.md`, con lo stesso id del passo 1, **prima** di creare il
   progetto: cosi' la dashboard lo adotta invece di scrivere il suo stub (quello con
   l'intestazione `- Specifiche Firmware`, che porta un FQBN di default sbagliato).
3. **Crea il progetto** dalla dashboard con lo stesso id: la configurazione si adatta al
   prompt — FQBN, gate e `use_json_schema` — e poi lanci.

Due trappole che sono costate run interi:

- **non incollare il prompt nell'editor della dashboard**: se lo fai, cancella prima
  l'intestazione dello stub, altrimenti resta in cima e il FQBN che contiene viene letto
  per primo;
- **il nome file scaricato deve essere `<id>.md`**: se il browser ci appende ` (1)`,
  rinominalo.

## 7. Checklist prima e dopo il run

Prima:
1. Il prompt esiste in `prompts/<id>.md` e la sua prima riga e' `# <id>`.
2. `projects/<id>.json` ha **tanti gate quanti ne elenca la sezione "Gate statici" del
   prompt**: se ne ha uno solo, e' il gate di ripiego della dashboard.
3. `use_json_schema` e' `false`, `num_predict` e' 8192, il `fqbn` e' quello della scheda.
4. Le librerie che il prompt impone sono installate (`arduino-cli lib list`): un errore
   di libreria non e' correggibile dal modello e brucia tutti i tentativi.

Dopo:
5. `runs/<id>/runs.jsonl`: `gates_ok=True` e `build_ok=True`. `build_ok` vale anche come
   "zero warning", perche' la compilazione promuove i warning a errori.
6. Ricompila lo snapshot a parte (`arduino-cli compile --fqbn <fqbn> --warnings all`) e
   leggi il codice: la pipeline verifica la forma, non il comportamento.
7. Controlla che i pin nel codice siano quelli della scheda scelta.

