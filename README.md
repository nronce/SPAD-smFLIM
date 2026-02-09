# SPAD512 Single-Molecule Lifetime Extraction

Release notebook for extracting single-molecule lifetimes from gated SPAD512 camera data (Pi Imaging). This is an updated, example-focused version of the original analysis, refined with the help of an AI assistant. Use it as a reference implementation and adapt it to your dataset and acquisition settings.

Reference: Wide-field fluorescence lifetime imaging of single molecules with a gated single-photon camera
https://www.nature.com/articles/s41377-025-01901-2

## Contents
- High-throughput FLIM - curated release.ipynb: main analysis notebook.
- SPAD_calib/: calibration data (IRF, t0, sigma maps).

## Data requirements
- Mask image: mask_DCR_from250kbinaryimages_threshold15.png (binary mask, DCR > 15 removed).
- Acquisition folder: gated PNG frames saved by Pi Imaging software (8-bit, interleaved N0/N1).
- If you use a different bit depth, update the pile-up correction scaling accordingly.

## Quickstart
1. Open High-throughput FLIM - curated release.ipynb.
2. Set data_folder_path to a single acquisition folder.
3. Set gate_offset (ns) and skip_initial_frames if needed.
4. Run the notebook top-to-bottom.

## Outputs
- Plots: lifetime histogram and spatial maps.
- lifetimes_summary.csv: per-emitter table with x/y center (px), lifetime (ns), and gate statistics (No_avg, N1_avg, Bo, B1).

## Disclaimer
This notebook is provided as an example for reproducible analysis. It is an updated version of older lab code and was edited with assistance from an AI system. Verify results and adapt thresholds and parameters for your experimental conditions.

## Authors and affiliations
- Nathan Ronceray (1)
- Salim Bennani (1)
- Marianna Fanouria Mitsioni (1,2)
- Nicole Siegel (3)
- Maria J. Marcaida (2)
- Claudio Bruschini (4)
- Edoardo Charbon (4)
- Rahul Roy (5)
- Matteo Dal Peraro (1)
- Guillermo P. Acuna (3,6)
- Aleksandra Radenovic (1,2)

1. Institute of Bioengineering, School of Engineering, EPFL, Lausanne, Switzerland.
2. NCCR Bio-Inspired Materials, EPFL, Lausanne, Switzerland.
3. Department of Physics, University of Fribourg, Fribourg, Switzerland.
4. AQUA, EPFL, Neuchatel, Switzerland.
5. Department of Chemical Engineering and Department of Bioengineering, Indian Institute of Science Bangalore, Bangalore, India.
6. National Center of Competences in Research Bio-Inspired Materials, University of Fribourg, 1700 Fribourg, Switzerland.

## Citation
Please cite the paper above when using this notebook in publications.

## License
This repository is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See LICENSE for details.
