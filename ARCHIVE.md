# Repository Archive Guide

This repository mixes source code with a large amount of training data and model artifacts. For a clean GitHub archive, keep the codebase in Git and move bulky outputs to LFS, releases, or external storage.

## Keep in Git

- Source code under `model/`, `trainer/`, `scripts/`, and `dataset/`
- Documentation such as `README.md`, `README_en.md`, and this file
- Small configuration files and metadata

## Ignore in Git

- Local editor files such as `.vscode/`
- Python caches such as `__pycache__/`
- Training outputs such as `checkpoints/`, `out/`, `reward_bench_results/`
- Large datasets such as `deepctrl-sft-data/` and `dataset/*.jsonl`
- Exported model bundles such as `MiniMind2/`

## Use Git LFS When You Need Versioned Binaries

If you still want selected artifacts in the repository history, use Git LFS for file types such as:

- `*.pth`
- `*.pt`
- `*.safetensors`
- `*.ckpt`
- `*.bin`
- `*.gguf`

Example:

```bash
git lfs install
git lfs track "*.pth" "*.pt" "*.safetensors" "*.ckpt" "*.bin" "*.gguf"
git add .gitattributes
```

## Prefer External Storage For Very Large Corpora

For multi-GB datasets and repeated training outputs, GitHub Releases, Hugging Face Hub, or object storage is usually a better fit than Git LFS. That keeps the main repository light and makes cloning much faster.

## Suggested Release Layout

- GitHub repo: code, docs, small metadata
- GitHub Release or Hugging Face: checkpoints and model exports
- External storage: raw corpora, large intermediate datasets, experiment logs

## Two Sync Paths

### 1. Minimal Code-Only Sync

Use this when you want the smallest, cleanest archive.

Keep the commit focused on source and docs, then exclude data and outputs with the ignore rules in `.gitignore`.

Typical add set:

- `README.md`, `README_en.md`, `LICENSE`, `ARCHIVE.md`
- `model/`, `trainer/`, `scripts/`, `dataset/*.py`
- Small config or metadata files that are required to run the code

Do not add:

- `checkpoints/`
- `MiniMind2/`
- `deepctrl-sft-data/`
- `reward_bench_results/`
- `dataset/*.jsonl`
- editor caches and local environment folders

### 2. Git LFS Sync

Use this when you want selected binary artifacts versioned with the repository.

The root `.gitattributes` already marks common model and data binaries for LFS. If you want to version existing files that are already tracked normally, run a one-time migration before pushing.

Example migration flow:

- `git lfs install`
- `git lfs track "*.pth" "*.pt" "*.safetensors" "*.ckpt" "*.bin" "*.gguf"`
- `git add .gitattributes`
- `git lfs migrate import --include="*.pth,*.pt,*.safetensors,*.ckpt,*.bin,*.gguf"`

If the artifact is very large or a dataset is repeatedly regenerated, prefer Releases or external storage instead of LFS.

## Recommended Weight Set

If the goal is to archive the project learning path without exploding repository size, keep only the final weights for each stage:

- `MiniMind2/model.safetensors`
- `checkpoints/pretrain_768.pth`
- `checkpoints/full_sft_768.pth`
- `checkpoints/lora_identity_768.pth`
- `checkpoints/lora_medical_768.pth`
- `checkpoints/dpo_768.pth`
- `checkpoints/reason_768.pth`
- `checkpoints/ppo_actor_768.pth`

Do not keep the `*_resume.pth` files unless you specifically need optimizer state for continuing training. Those files are much larger and are usually not worth archiving for a public GitHub repo.

If you want a lighter archive, the minimum useful set is just:

- `MiniMind2/model.safetensors`
- `checkpoints/pretrain_768.pth`
- `checkpoints/full_sft_768.pth`
- `checkpoints/dpo_768.pth`
- `checkpoints/reason_768.pth`

## Ready-To-Run Commands

### Code-Only Push

Use this when you want to publish only source code, docs, and small metadata.

```bash
git add README.md README_en.md LICENSE ARCHIVE.md .gitignore .gitattributes
git add model trainer scripts dataset/*.py images
git commit -m "Prepare archive for GitHub"
git push origin main
```

If you want to review the exact set first, run:

```bash
git status --short
git diff --stat
```

### LFS Push

Use this when you also want to version selected binaries through Git LFS.

```bash
git lfs install
git lfs track "*.pth" "*.pt" "*.safetensors" "*.ckpt" "*.bin" "*.gguf" "*.npy" "*.joblib" "*.parquet"
git add .gitattributes
git add README.md README_en.md LICENSE ARCHIVE.md .gitignore
git add model trainer scripts dataset/*.py images
git add checkpoints MiniMind2
git commit -m "Archive code and LFS assets"
git push origin main
```

If files were already committed without LFS and you want to rewrite history, use `git lfs migrate import` before pushing.
