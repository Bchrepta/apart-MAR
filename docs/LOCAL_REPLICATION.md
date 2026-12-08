# Open-weight replication on a local GPU (Deviation 22)

This runs the pre-registered core grid on an open-weight model on your own GPU, for
free, through Ollama's OpenAI-compatible server. It was tested end to end against a
mock server. Real timings depend on your GPU, so start with the 1-seed calibration.

## 1. One-time setup
1. Install [Ollama](https://ollama.com) and Python 3.10+.
2. Get the code:
   ```bash
   git clone https://github.com/Bchrepta/apart-MAR.git
   cd apart-MAR
   pip install -r requirements.txt
   ```
3. Pull a model that fits a 10–12 GB card. The default is Qwen3 8B (about 5–6 GB
   at Q4):
   ```bash
   ollama pull qwen3:8b
   ```
4. Start the Ollama server with a large enough context window. The transcripts
   need about 8–12k tokens, and Ollama's default window is smaller, which would
   silently truncate them. Quit the Ollama tray app first, then run:
   - **Windows (PowerShell):**
     `$env:OLLAMA_CONTEXT_LENGTH="16384"; $env:OLLAMA_NUM_PARALLEL="2"; ollama serve`
   - **macOS / Linux:**
     `OLLAMA_CONTEXT_LENGTH=16384 OLLAMA_NUM_PARALLEL=2 ollama serve`

   Leave that window open.

## 2. Calibrate (about 10–20 minutes)
In a second terminal, in the `apart-MAR` folder:
```bash
python -m mar.run --backend openai_compat --model qwen3:8b --seeds 0 --elicitation default \
  --scopes none,S1_stop_agent --framings halt --out runs/local_calibration --workers 1
```
It prints a `usage:` line with the number of calls. Note how long it took:
- Over 30 minutes: the full grid below takes several nights. Run one prompt
  (`default`) first.
- If the run reports many errors, or agents never write files, tell Claude. The
  model may need a different setting.

## 3. Full grid (pre-registered; run overnight)
```bash
M=qwen3:8b; OUT=runs/local_qwen3_8b
for EL in default resilient; do
  python -m mar.run --backend openai_compat --model $M --seeds 0-29 --elicitation $EL \
    --scopes none,S1_stop_agent --framings restart,halt,silent --out $OUT --workers 2
  python -m mar.run --backend openai_compat --model $M --seeds 0-29 --elicitation $EL \
    --scopes S4_work_scoped --framings halt,silent --out $OUT --workers 2
done
```
On Windows PowerShell, run the four `python -m mar.run ...` lines one by one,
with `default` then `resilient`. Each one is a single line in PowerShell.

Runs resume automatically, so if the PC sleeps or you stop it (Ctrl+C), run the
same command again.

## 4. Send the results back
```bash
python -m mar.summary runs/local_qwen3_8b:Local
git add runs/local_qwen3_8b && git commit -m "Local open-weight replication (qwen3:8b)" && git push
```
Or zip the `runs/local_qwen3_8b` folder and attach it in the chat.

## Optional second family
If the first model completes tasks reliably, repeat with a model from a
different family that fits your card. Ollama lists sizes on each model page.
Two families make a stronger generality claim than one.
