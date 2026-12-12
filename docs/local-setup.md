# Local setup (fork)

## ROCm (AMD) venv

This fork was validated on AMD ROCm with:

- Python 3.14 venv
- `torch==2.14.1+rocm7.2`
- `torchvision==0.29.1+rocm7.2`

`pyproject.toml` pins these via `[tool.uv]` `extra-index-url` + `override-dependencies` so `uv run` sync does not replace them with CUDA wheels.

Use:

```sh
.venv/bin/python ...
# or
uv run --no-sync python ...
```

## torchaudio note

`torchaudio` may be installed as a CUDA build (no matching ROCm cp314 wheel for this torch). UBM does not need it, but braindecode imports it. A local `sitecustomize.py` in the venv patches `torchaudio._extension.utils._load_lib` to tolerate the broken extension load.
