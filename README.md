# Welcome to flare-test

Welcome! This repository is where you join the NVIDIA FLARE project `flare-test`.
Once you have joined, you can submit federated learning jobs to it from your own machine.

Your GitHub username must be on the roster in [participants.yml](participants.yml).
Ask the organizer to add you if it is missing.

## 1. Install NVFlare and the GitHub CLI

```bash
python -m pip install nvflare
```

If the organizer shared an NVFlare wheel, install that file instead.
Install the [GitHub CLI](https://cli.github.com/) and sign in:

```bash
gh auth login --hostname github.com
```

## 2. Join

Run this in a private folder outside your code repositories:

```bash
nvflare join github://pcnudde/nvflare-enroll-test
```

The command posts a certificate request as an issue here, waits for it to be signed and builds your
startup kit under `workspace/flare-test/prod_00/`. Keep the kit private. It identifies you to the project.
