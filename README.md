# EpiQL

EpiQL is a declarative, Datalog-inspired language for simulating the spread of
infectious diseases. A model declares relations (people, contact pools, disease states)
and rules that derive new facts from existing ones, including random draws such as "this
contact leads to an infection with probability *p*". The interpreter runs the rules over
discrete timesteps on a population dataset. Underneath, it compiles every rule to a query
plan and runs it on a query engine.

> **About this repository.** EpiQL is shipped as a Docker image. The image contains EpiQL as pre-built binaries, with the example models, the tutorial and the example data. It does not contain the source code. The source code is subject to ongoing research, we aim to release it in the future.

## Getting Started

EpiQL comes as a Docker image: a package that holds the EpiQL programs and everything they
need. Docker runs it the same way on Windows, Mac and Linux, and you do not need to install or
build anything else.

This repository contains `compose.yaml`, which tells Docker which version of EpiQL to start and
how, and this guide. The image itself is not in it: Docker downloads it from GitHub's container
registry the first time you start EpiQL. Your clone of the repository is also where EpiQL keeps
your work, and `git pull` updates EpiQL. Once EpiQL runs, you use it in your web browser, at
http://localhost:8780.

## 1. Install Docker (once)

- **Windows and Mac:** install [Docker Desktop](https://www.docker.com/products/docker-desktop/)
  and start it. Docker Desktop must be running whenever you use EpiQL.
- **Linux:** install [Docker Engine](https://docs.docker.com/engine/install/) with the Compose
  plugin, and add yourself to the `docker` group so you do not need `sudo`
  (`sudo usermod -aG docker $USER`, then log out and in again).

## 2. Get EpiQL (once)

Clone the repository where you want to keep your EpiQL work:

```bash
git clone https://github.com/UHasselt-DSI-Data-Systems-Lab/EpiQL.git epiql
cd epiql
```

All the commands below are typed in this folder.

## 3. Start and stop EpiQL

```bash
docker compose up -d      # start EpiQL in the background
```

The first time, Docker downloads the image first (about 130 MB, 440 MB once unpacked), which
takes a few minutes.
Then open http://localhost:8780 in your browser. EpiQL keeps running when you close the browser
or the terminal, until you stop it:

```bash
docker compose down       # stop EpiQL
```

Your work is kept in the folder: start EpiQL again and everything is still there.

Once `docker compose up -d` has started EpiQL, Docker Desktop lists it under *Containers* as
*epiql*: you can stop and start it there with the buttons, open it with the link `8780:8780`,
and see what it printed under *Logs*. Two exceptions: `docker compose down` removes it from that
list, and after an update (section 6) the start button would start the old version. In both
cases, start it with `docker compose up -d` again.

If something does not work, `docker compose logs` shows what EpiQL printed.

EpiQL is only reachable from your own computer, not from others on your network.

## 4. Your files

After the first start the folder contains:

```
epiql/
  compose.yaml
  README.md
  workspace/      your models, experiments and analyses
    models/       the models you wrote or changed
    experiments/  every experiment you ran, with the raw output of each run
  data/           the datasets
```

The raw output of
your experiments (CSV or Parquet files) is in `workspace/experiments/`, so you can analyse it
with other software too. `workspace/` and `data/` are in the repository's `.gitignore`, so
`git pull` never modifies your work.

### Datasets

- **Built-in datasets** (`tiny-town`, and `bel-10k` to `bel-11M`) are listed in the *Data* tab.
  Tiny Town comes with the image. The Belgian ones are large and are downloaded when you need
  them: click *Download* next to the dataset in the *Data* tab.
- **Your own datasets:** add them in the *Data* tab, or put the files in `data/` yourself.

Each time EpiQL starts, it puts back the built-in datasets' description files (`tiny-town.json`,
`bel-10k.json`, …), the `tiny-town` folder, `download.py` and `README.md` in `data/`, as they
come with the image. Do not change those: a change is lost at the next start. To change one,
copy it under a new name first. Everything else in `data/` is left alone, including downloaded
data and your own datasets.

## 5. Settings

Three settings can be changed without editing `compose.yaml` (keep it unchanged, so that
`git pull` can update it). Put them in a file named `.env` next to `compose.yaml` (ignored by
Git), one per line, for example:

```
EPIQL_PORT=8790
```

- `EPIQL_PORT`: the port in the address (default 8780, so http://localhost:8780). Change it if
  8780 is already in use;
- `EPIQL_HOME`: another folder for your work (default: the folder of `compose.yaml`). It must
  exist already;
- `EPIQL_IMAGE`: which image to start (default: the version `compose.yaml` names). Only needed to
  run another version, see below.

They take effect at the next `docker compose up -d`.

## 6. A new version

```bash
git pull                  # fetch the new compose.yaml (and this guide)
docker compose up -d      # download the new version if needed, and start it
```

`docker compose up -d` sees that `compose.yaml` names a version it does not have yet,
downloads it, and replaces the running EpiQL with it.

Older versions stay on your computer. To go back to one, put this line in `.env`:

```
EPIQL_IMAGE=ghcr.io/uhasselt-dsi-data-systems-lab/epiql:<version>
```

To see which versions you have, and to remove one to save space:

```bash
docker image ls ghcr.io/uhasselt-dsi-data-systems-lab/epiql
docker image rm ghcr.io/uhasselt-dsi-data-systems-lab/epiql:<version>
```

## 7. The command-line interpreter

Besides the web interface, the image has `epiql`, which runs one program from a config file.
Put the config file in the folder, for example `workspace/cli/config.json`, and write its paths
as EpiQL sees the folder, starting with `/epiql` (which stands for the `epiql` folder):

```json
{
  "epiql_program_path": "/epiql/workspace/cli/baseline.epiql",
  "input_datasets": "/epiql/data/bel-10k.json",
  "output_dir": "/epiql/workspace/cli/out",
  "timesteps": 240,
  "output_format": "csv"
}
```

Then:

```bash
docker compose run --rm epiql epiql --config /epiql/workspace/cli/config.json
```

The output appears in `workspace/cli/out/`. The output folder must not exist yet. (`--rm`
removes the container that ran the command afterwards; the output stays.) To see these results
in the web interface, import them in the *Analyze* tab, with *Import results…*.

## Without Compose

`docker compose up -d` does the same as this one command, typed in the `epiql` folder (on
Windows, write it on one line without the `\`, and `${PWD}` for `$PWD`; use the version that
`compose.yaml` names):

```bash
docker run -d --name epiql --init \
  -p 127.0.0.1:8780:8780 \
  --mount type=bind,source="$PWD",target=/epiql \
  ghcr.io/uhasselt-dsi-data-systems-lab/epiql:0.2.1
```

Stop it with `docker stop epiql`, remove it with `docker rm epiql`, and start a new one with the
same command.
