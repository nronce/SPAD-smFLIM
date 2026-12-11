# SPAD-smFLIM

[![Paper](https://img.shields.io/badge/Light%20Sci.%20Appl.-10.1038%2Fs41377--025--01901--2-blue)](https://doi.org/10.1038/s41377-025-01901-2)
[![Data](https://img.shields.io/badge/Zenodo-10.5281%2Fzenodo.15570984-brightgreen)](https://doi.org/10.5281/zenodo.15570984)

Reference notebook for extracting single-molecule fluorescence lifetimes from gated SPAD512 camera data (Pi Imaging), as used in

> N. Ronceray, S. Bennani, M. F. Mitsioni, N. Siegel, M. J. Marcaida, C. Bruschini, E. Charbon, R. Roy, M. Dal Peraro, G. P. Acuna & A. Radenovic.
> **Wide-field fluorescence lifetime imaging of single molecules with a gated single-photon camera.**
> *Light: Science & Applications* (2025). https://doi.org/10.1038/s41377-025-01901-2

The notebook detects emitters, sums the counts of two time gates around each one after pile-up correction, finds the frame where the molecule switches off, and computes a lifetime from the gate ratio. It is a curated version of the lab code used for the paper, edited with the help of an AI assistant.

## Contents

| | |
|---|---|
| [`High-throughput FLIM - curated release.ipynb`](High-throughput%20FLIM%20-%20curated%20release.ipynb) | the analysis notebook |
| [`requirements.txt`](requirements.txt) | Python dependencies |
| [`LICENSE`](LICENSE) | CC BY 4.0 |

## Data

The [Zenodo record](https://doi.org/10.5281/zenodo.15570984) holds the source data behind Figs. 2–4 of the paper.
The raw gated acquisitions are not public, so the notebook documents the method rather than reproducing the figures from raw data.

To run it on your own SPAD512 data, you need:

- a folder of gated 8-bit PNG frames saved by the Pi Imaging software, with the two gates interleaved (N0, N1, N0, …);
- a binary mask of hot pixels for your own camera, built from dark acquisitions (the paper excludes pixels with a dark count rate above 15), saved as `mask_DCR_from250kbinaryimages_threshold15.png` or renamed in the notebook.

## Quick start

```bash
git clone https://github.com/nronce/SPAD-smFLIM.git
cd SPAD-smFLIM
pip install -r requirements.txt
```

Then, in the notebook:

1. Set `data_folder_path` to one acquisition folder.
2. Set `gate_offset` (ns, the delay between the two gates) and `skip_initial_frames`.
3. Run the notebook top to bottom.

For another bit depth, change the 255 scaling in `pileup_correction`.

## Outputs

- lifetime histogram and maps of detected and analysed emitters;
- `lifetimes_summary.csv`: one row per emitter with x, y (px), lifetime (ns) and gate statistics (`No_avg`, `N1_avg`, `Bo`, `B1`).

## Citation

If you use this notebook, please cite the paper above and the dataset (doi:[10.5281/zenodo.15570984](https://doi.org/10.5281/zenodo.15570984)).

## License

[CC BY 4.0](LICENSE).
