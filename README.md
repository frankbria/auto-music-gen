# Auto Music Gen

> A step-by-step terminal wizard for generating music with ACE-Step 1.5, on your own GPU or a rented RunPod one.

For people running [ACE-Step 1.5](https://github.com/ACE-Music/ACE-Step-1.5) who'd rather answer a few prompts than
write API calls. You describe the music, pick style tags, add lyrics or choose instrumental, and set duration
and quality. The wizard submits the job to ACE-Step's API server, shows progress, and saves the audio with its
settings.

> [!WARNING]
> **It doesn't start from a fresh clone.** `tui/app.py` imports `auto_music_gen.output.manager`, but the
> `output/` line in `.gitignore` kept that package out of the repository. A clean install stops with
> `ModuleNotFoundError: No module named 'auto_music_gen.output'` before the first prompt. Until the package is
> committed, there's no demo run or screenshot.

> [!CAUTION]
> **RunPod mode rents a paid GPU and mostly leaves shutting it down to you.** The wizard terminates the pod
> in one case only: the pod started, but the ACE-Step server on it didn't answer within 180 seconds. Once a
> pod exists, the wizard doesn't stop it if the pod doesn't start within 300 seconds, when you quit, after
> an error, or after Ctrl-C. On exit the wizard only closes its HTTP connection, it has no idle timer, and the
> `auto_destroy` setting is never read. The pod may keep billing, so after every RunPod session check the
> RunPod console and stop it there.

## Requirements

- Python 3.11+ and [uv](https://docs.astral.sh/uv/).
- **Local mode:** a reachable ACE-Step API server, or an ACE-Step 1.5 install it can start. The wizard
  doesn't require a GPU. If `nvidia-smi` works on this machine, it uses the free VRAM to warn when a job may
  not fit. That check always looks at the machine the wizard runs on, even in RunPod mode.
- **RunPod mode:** a RunPod account and API key. You pay RunPod for the pod while it runs.

## Install and run

```sh
git clone https://github.com/frankbria/auto-music-gen.git
cd auto-music-gen
uv sync
uv run musicgen                      # or: uv run python -m auto_music_gen
uv run musicgen --config path/to/config.toml
```

`--config` is the only option. The other files it reads are set out in [Configuration](#configuration).

## How a session goes

1. **Execution mode:** `[1] Local server` (default) or `[2] RunPod (cloud GPU)`.
2. **Connect.**
   - *Local:* checks `GET /health` at `server.base_url`. If nothing answers, it looks for ACE-Step in
     `acestep.install_dir` (or `ACESTEP_INSTALL_DIR`), then in `~/projects/ACE-Step-1.5`,
     `~/ACE-Step-1.5`, `../ACE-Step-1.5` and `./ACE-Step-1.5`. A configured folder only has to exist; a folder
     found by the search must also contain a `pyproject.toml`. It offers to start the server there with `uv run acestep-api` and waits up to 120
     seconds. When you quit, it asks whether to stop a server it started.
   - *RunPod:* asks for the API key if none is configured, then lists the GPU choices with the hourly prices
     hard-coded in `client/runpod.py` (RTX 4090 $0.69, A100 80GB $1.64, H100 $3.89; RunPod's real prices may
     differ). After you confirm, it creates a Secure Cloud pod from the `acestep/acestep:latest` image with a
     20 GB disk, plus a 50 GB volume if you set `volume_id`. It then waits up to 5 minutes for the pod and 3
     minutes for the server.
3. **Generate.** Prompts for a description, optional style tags, lyrics (type them, load a file, or
   instrumental, the default), then shows the default settings and asks whether to customize them: duration
   (clamped to 10–600 s), batch size (clamped to 1–8), format mp3/wav/flac, inference steps and guidance
   scale. It warns if the job may not fit in this machine's VRAM (when `nvidia-smi` is available), submits it and polls for up to 30 minutes.
4. **Save.** It downloads each sample to a new folder under `output.output_dir`, along with the request's metadata.
   The file extension comes from `generation.audio_format` in the config, not from the format you chose at
   the prompt.
5. **Again or quit:** `[g]` and `[n]` both start a new generation from step 1; `[q]` quits.

## Configuration

Copy [`config.example.toml`](config.example.toml) to `config.toml`. The first file found is used: the
`--config` path, then `./config.toml`, then `~/.config/auto-music-gen/config.toml`. With none, the defaults below apply.

| Section | Key | Default | Used for |
|---|---|---|---|
| `server` | `base_url` | `http://127.0.0.1:8001` | ACE-Step API in local mode |
| `server` | `api_key` | empty | Sent as `Authorization: Bearer …` in local mode only |
| `acestep` | `install_dir` | empty (auto-detect) | Where to start `uv run acestep-api` |
| `acestep` | `port` | `8001` | Stored for the local server launcher. The client still uses `server.base_url`, so keep the two in step |
| `generation` | `audio_format`, `batch_size`, `inference_steps`, `guidance_scale`, `audio_duration` | `mp3`, `1`, `8`, `7.0`, `120` | Defaults shown at the settings step |
| `output` | `output_dir` | `output` | Where samples are saved, relative to the current folder |
| `runpod` | `api_key` | empty | RunPod key |
| `runpod` | `template_id`, `volume_id` | empty | Optional pod template and persistent volume |
| `runpod` | `gpu_type`, `auto_destroy` | | **Not used.** The GPU comes from the menu, and pod cleanup ignores `auto_destroy` (see the caution above) |

Secrets can also come from the environment or from a `.env` file in the current folder (see
[`.env.example`](.env.example)): `RUNPOD_API_KEY`, `ACESTEP_API_KEY` and `ACESTEP_INSTALL_DIR`. A variable
already set in your shell wins over `.env`, and either one wins over `config.toml`.

## Contributing

Issues and pull requests are welcome. The dev tools are in the `dev` dependency group:

```sh
uv sync
uv run pytest
uv run ruff check .
```

Some tests (`tests/test_output/`) import the missing `output` package, so they fail for the same reason the
app does.

## License

No license file yet. `pyproject.toml` declares MIT.
