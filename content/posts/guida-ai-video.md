---
title: Guida AI Video
date: 2026-12-18T11:51:00.000+01:00
cover:
  hiddenInList: false
draft: false
categories:
  - Guide
tags:
  - Video
---
# Guida Rapida: Generazione Video AI & Clonazione Vocale (8 GB VRAM)

Configurazione hardware di riferimento: **Lenovo P16 – NVIDIA RTX PRO 1000 Blackwell (8 GB VRAM) + 32 GB RAM** su Windows 11 con **WSL2 Debian**.

---

## 1. Attivazione Ambiente (Primo comando ad ogni sessione)

Apri il terminale **Debian** ed entra nell'ambiente virtuale Python:

```bash
cd ~/LongCat-Video && source venv/bin/activate
```
*(Verifica che all'inizio della riga compaia `(venv)`).*

---

## 2. Generazione Video da Testo (Text-to-Video)

Usa lo script ottimizzato `run_8gb_fast.py` per generare clip da zero descrivendo la scena in inglese:

```bash
PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True python run_8gb_fast.py \
  --prompt "A golden retriever puppy running happily on a sunny green meadow, realistic photography, high detail, smooth motion." \
  --height 320 --width 512 --num_frames 17 --steps 8 \
  --output video_generato.mp4 && cp video_generato.mp4 /mnt/c/Users/giova/Desktop/video_generato.mp4
```

### Parametri principali
* `--num_frames`: `17` (~1,1 sec a 15 fps), `33` (~2,2 sec), `49` (~3,2 sec).
* `--steps`: `8` o `16` (usa il LoRA veloce distillato).
* `--seed`: cambia il numero (es. `--seed 123`) per generare una variante diversa a parità di prompt.

---

## 3. Clonazione Vocale con Applio (su Windows 11)

### A. Estrazione audio pulito da un video (su Debian)
```bash
ffmpeg -y -i /mnt/c/Users/giova/Desktop/nome_video.mp4 -vn -ar 40000 -ac 1 /mnt/c/Users/giova/Desktop/voce_campione.wav
```

### A2. Conversione vocale registrato (.ogg / .m4a / .mp3) in .wav (su Debian)
Prima di caricare la tua registrazione in Applio (o nello script Avatar), convertila in formato `.wav` standard:
```bash
ffmpeg -y -i /mnt/c/Users/giova/Desktop/audio.ogg -ar 40000 -ac 1 /mnt/c/Users/giova/Desktop/audio_convertito.wav
```

### B. Addestramento di una nuova voce (scheda *Addestramento*)
1. Avvia `D:\Applio\run-applio.bat` e apri nel browser `http://127.0.0.1:6969`.
2. Inserisci il **Nome del Modello** (es. `Leo`) e copia il file audio dentro `D:\Applio\assets\datasets\Leo\`.
3. Seleziona **Frequenza di campionamento `40000`**, clicca su **Pre-elabora Dataset**, poi su **Estrai Caratteristiche**.
4. Imposta **Dimensione Batch `1`** ed **Epoche Totali `200`**, quindi clicca su **Avvia Addestramento**.

### C. Conversione della traccia audio (scheda *Convert Audio*)
1. Seleziona il **Modello Vocale** (`.pth`) e il **File Indice** (`.index`).
2. Carica la tua registrazione vocale e imposta:
   * **Index Rate (Search Feature Ratio):** `0.80` (forza il timbro reale del modello).
   * **Pitch (Tono):** `+8` / `+10` semitoni per adattare una voce adulta a un bambino (`0` per voce adulta).
3. Scarica il file generato sul Desktop come `audio_output.wav`.
4. **Importante:** chiudi la finestra nera `cmd` di Applio prima di avviare la generazione video per liberare tutta la VRAM.

---

## 4. Generazione Video Parlante con Labiale Sincronizzato (Avatar)

### A. Estrazione di un fotogramma nitido da un video (opzionale)
```bash
ffmpeg -y -ss 00:00:04 -i /mnt/c/Users/giova/Desktop/nome_video.mp4 -frames:v 1 -q:v 2 /mnt/c/Users/giova/Desktop/foto_viso.jpg
```

### B. Calcolo dei frame in base all'audio
Formula: **`(secondi_audio × 16) + 1`**
* Esempio: per 4,5 secondi di audio → `(4,5 × 16) + 1 = 73` frame.

### C. Comando di generazione e salvataggio su Desktop
```bash
ffmpeg -y -i /mnt/c/Users/giova/Desktop/audio_output.wav -ar 16000 -ac 1 audio_16k.wav && \
PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True python run_avatar_8gb.py \
  --image /mnt/c/Users/giova/Desktop/foto_viso.jpg \
  --audio audio_16k.wav \
  --num_frames 73 --steps 12 \
  --prompt "A young boy speaking and cheering naturally at the camera, subtle head movement, realistic lighting, natural facial expression." \
  --output risultato_avatar && \
cp risultato_avatar.mp4 /mnt/c/Users/giova/Desktop/risultato_avatar.mp4
```

---

## 5. Consigli per Affinare la Naturalezza del Video Avatar

Se il movimento del viso o delle labbra risulta artificiale o troppo rigido, agisci su questi tre fattori:

1. **Aumenta gli step di denoising (`--steps 20` o `24`):**
   * Con `12` step il modello ha meno iterazioni per rifinire la pelle, i denti e le transizioni tra un fotogramma e l'altro. Portarlo a `20` migliora nettamente il realismo.
2. **Scegli un fotogramma di partenza con espressione neutra o bocca socchiusa:**
   * Se il frame estratto (`leo.jpg`) ha già la bocca molto aperta o una smorfia marcata, il modello tende a deformare i tratti quando cerca di chiudere le labbra. Un'espressione rilassata produce movimenti molto più naturali.
3. **Usa un prompt sobrio e naturale:**
   * Parole come *"shouting"* (urlare) spingono il modello a esagerare l'apertura della bocca. Preferisci descrizioni più misurate come:
     `"A young boy talking enthusiastically to the camera, natural head movements, realistic skin texture, soft natural lighting."`

---

## 6. Manutenzione e Risoluzione Problemi

* **Monitoraggio GPU e VRAM in tempo reale** (in un secondo terminale Debian):
  ```bash
  watch -n 2 nvidia-smi
  ```
* **Reset completo della memoria WSL2** (da eseguire in **PowerShell** su Windows 11 in caso di errore `CUDA driver error: device not ready` o rallentamenti del PC):
  ```powershell
  wsl --shutdown
  ```
