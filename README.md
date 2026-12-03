<h1 align="center">Plot Projector Topomaps for Raw Data</h1>

<p align="center">
  Plot the SSP projectors stored in a continuous MEG/EEG raw file as scalp topomaps.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.740"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.740-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Plot the SSP projectors stored in a continuous MEG/EEG raw file as scalp topomaps.**

The app reads a continuous MEG/EEG `.fif` file with `mne.io.read_raw_fif` and plots the SSP (Signal Space Projection) projectors held in its measurement info with [`mne.viz.plot_projs_topomap`](https://mne.tools/stable/generated/mne.viz.plot_projs_topomap.html), one topomap per projector and channel type. Use it as a quality-control step to inspect the spatial pattern of each projector (e.g. ECG/EOG SSP vectors computed earlier in a pipeline) before deciding whether to apply them. The raw file must contain at least one projector. The data are not modified and no data file is written: the figure is saved to `out_figs/projs_topomap.png` and added to `product.json`.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `generic/image/png` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.740](https://doi.org/10.25663/brainlife.app.740) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG data containing the SSP projectors to plot. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_figs` | `generic/image/png` | Topomap of the projectors found in the raw file (`projs_topomap.png`). |

<details>
<summary><b>Parameters</b> (17)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `ch_type` | string | `None` | Channel type whose projectors are plotted: `mag`, `grad` or `eeg`. Blank plots the projectors of all channel types present. Any other value stops the App with an error message in `product.json`. |
| `sensors` | boolean | `required` | Draw sensor markers (`true`: black circles). Must not be blank. |
| `show_names` | boolean | `None` | Show channel names next to the markers. Blank: no names. |
| `contours` | number | `required` | Number of contour lines (`0`: none). Must not be blank. |
| `outlines` | string | `None` | `head` draws the head outline. Blank: no outline. |
| `sphere` | string | `None` | Sphere used for the head outline. Blank: fitted to the digitization points when enough are available, else a default sphere. |
| `image_interp` | string | `required` | Interpolation method: `cubic`, `linear` or `nearest`. Must not be blank. |
| `extrapolate` | string | `required` | Extrapolation beyond the sensors: `auto`, `box`, `local` or `head`. Must not be blank. |
| `border` | string or number | `required` | Value extrapolated to the topomap borders (`mean` or a number). Must not be blank. |
| `res` | number | `required` | Topomap image resolution in pixels per side. Must not be blank. |
| `size` | number | `required` | Side length of each subplot in inches. Must not be blank. |
| `cmap` | string | `None` | Matplotlib colormap. Blank: `Reds` for all-positive or all-negative data, `RdBu_r` otherwise. |
| `vlim` | string | `required` | Colormap limits: `joint` computes them jointly across projectors of the same channel type. Must not be blank. |
| `cnorm` | string | `None` | Colormap normalization (overrides `vlim` when set). Blank: linear. |
| `colorbar` | boolean | `None` | Plot a colorbar. Blank: no colorbar. |
| `cbar_fmt` | string | `None` | Format string for the colorbar tick labels (e.g. `%3.1f`). Blank: Matplotlib default. |
| `units` | string | `None` | Colorbar label. Blank: `AU` (arbitrary units). |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.740](https://doi.org/10.25663/brainlife.app.740).
2. Select the continuous MEG/EEG raw data that carries SSP projectors as the input `mne` (`neuro/meeg/mne/raw`).
3. Set the plotting parameters (see [Configuration Parameters](#configuration-parameters)); the keys marked `required` must not be left blank.
4. Press **Execute**.
5. The App writes `out_figs/projs_topomap.png` to the task directory and shows it in the task's product view (`product.json`). The registration declares no output dataset, so nothing is saved to the project data.

The brainlife.io registration currently runs an upstream copy of this App rather than this repository; see [Technical Details](#technical-details).

### Locally

Requires Singularity/Apptainer (the container image is `brainlifemeeg/mne:1.12.1`, as named in `main`).

1. Clone the repository with its `brainlife_utils` submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/plot-proj-topomaps-raw.git
   cd plot-proj-topomaps-raw
   ```

2. Create `config.json` with the input and the plotting parameters (replace the placeholder path):

   ```json
   {
     "mne": "/path/to/sub-01_task-example_raw.fif",
     "ch_type": "",
     "sensors": true,
     "show_names": false,
     "contours": 6,
     "outlines": "head",
     "sphere": "",
     "image_interp": "cubic",
     "extrapolate": "auto",
     "border": "mean",
     "res": 64,
     "size": 1,
     "cmap": "",
     "vlim": "joint",
     "cnorm": "",
     "colorbar": true,
     "cbar_fmt": "%3.1f",
     "units": ""
   }
   ```

3. Run the App:

   ```bash
   ./main
   ```

4. Find the figure in `out_figs/projs_topomap.png` and the metadata in `product.json`.

## Configuration Parameters

`main.py` reads every key below with `config[...]`, so each key must be present in `config.json`. `load_config()` turns a blank value (`""`) into `None`, which is passed to `mne.viz.plot_projs_topomap` unchanged (except `ch_type`, see below). For the keys whose default is `None` this selects MNE's behaviour described in the table; for the keys marked `required` a blank value makes MNE raise an error, so they must be given a value. `mne` is the only key checked up front (`require_config_keys`); a missing `mne` produces an error entry in `product.json` and a clean exit.

| key | type | default | description |
|---|---|---|---|
| `mne` | string | `required` | Path to the continuous MEG/EEG raw `.fif` file (input, `neuro/meeg/mne/raw`). |
| `ch_type` | string | `None` | Channel type whose projectors are plotted: `mag`, `grad` (gradiometers are collected in pairs and the RMS of each pair is plotted) or `eeg`. Blank plots the projectors of all channel types present. Any other value stops the App with an error message in `product.json`; so does a value for which the data hold no projector. |
| `sensors` | boolean | `required` | Add markers for the sensor locations; `true` draws black circles. Must not be blank. |
| `show_names` | boolean | `None` | Show channel names next to each sensor marker. Blank: names are not shown. |
| `contours` | number | `required` | Number of contour lines to draw; `0` draws none. Must not be blank. |
| `outlines` | string | `None` | `head` draws the default head outline. Blank: nothing is drawn. |
| `sphere` | string | `None` | Sphere parameters used for the head outline. Blank is equivalent to `auto` when enough digitization points are available, and to a default sphere (0, 0, 0, 0.095 m) otherwise. |
| `image_interp` | string | `required` | Interpolation method of the topomap image: `cubic`, `linear` or `nearest`. Must not be blank. |
| `extrapolate` | string | `required` | How far the topomap image is extrapolated beyond the sensor locations: `auto`, `box`, `local` or `head`. Must not be blank. |
| `border` | string or number | `required` | Value extrapolated to the topomap borders; `mean` gives each extrapolated point the average of its neighbours. Must not be blank. |
| `res` | number | `required` | Resolution of the topomap image (pixels along each side). Must not be blank. |
| `size` | number | `required` | Side length of each subplot, in inches. Must not be blank. |
| `cmap` | string | `None` | Matplotlib colormap. Blank: `Reds` for all-positive or all-negative data, `RdBu_r` otherwise. |
| `vlim` | string | `required` | Colormap limits. `joint` computes them jointly across all projectors of the same channel type. Must not be blank. |
| `cnorm` | string | `None` | Colormap normalization, overriding `vlim` when set. Blank: linear normalization. |
| `colorbar` | boolean | `None` | Plot a colorbar in the rightmost column of the figure. Blank: no colorbar. |
| `cbar_fmt` | string | `None` | Formatting string for the colorbar tick labels (e.g. `%3.1f`). Blank: Matplotlib's default format. |
| `units` | string | `None` | Units for the colorbar label. Blank: the label is `AU` (arbitrary units). Ignored when no colorbar is drawn. |

## Technical Details

- The figure is created with `show=False` and saved with `fig.savefig` to `out_figs/projs_topomap.png`; `product.json` holds an info message and the same image.
- Values are handed to MNE exactly as they appear in `config.json`. Use JSON booleans (`true`/`false`) for `sensors`, `show_names` and `colorbar`: for instance the string `"true"` for `sensors` is read by MNE as a Matplotlib marker format and rejected.
- `ch_type`: `Raw.plot_projs_topomap(ch_type=...)` of MNE 1.12.1 (the version in the container image) drops every projector when a channel type is given ("Nothing to plot"), because it compares each projector's channel type to a list instead of to the requested string. The App therefore keeps the projectors whose channels all have the requested type and plots them with `mne.viz.plot_projs_topomap`, the function that method wraps. Projectors that mix channel types are not plotted when `ch_type` is set. The planar-gradiometer types `planar1` and `planar2` are not offered: projectors are matched on the channel type `grad`.
- `config.json` files may also contain the keys `axes` and `show`; `main.py` does not read them (the figure always gets a fresh set of axes and `show=False`).
- The brainlife.io registration of this App (DOI `10.25663/brainlife.app.740`, "Plot all projectors") currently points at the upstream repository [`dnacombo/app-plot_proj_topomaps-raw`](https://github.com/dnacombo/app-plot_proj_topomaps-raw) (branch `master`), not at this repository, and its `config` does not expose `cnorm`, `image_interp` and `size`, which this repository's `main.py` reads. It declares one input and no outputs. Until the registration points at this repository and branch, those three parameters can only be set by editing `config.json` locally.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Plot Projector Topomaps for Raw Data. brainlife.io App. [doi:10.25663/brainlife.app.740](https://doi.org/10.25663/brainlife.app.740)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
