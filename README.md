# nitration-nmr-data

A mirror of five files from a public Zenodo dataset of benchtop (low-field) 1H NMR spectra
recorded for the nitration of 2-chlorobenzoic acid. The files are byte-identical copies of the
originals; their SHA-256 checksums are in `SHA256SUMS`.

## Original source

P. Sagmeister, R. Hierzegger, J. D. Williams, C. O. Kappe, S. Kowarik.
*Training data for benchtop NMR and UV/vis spectroscopy for Artificial Neural Networks.*
Zenodo, 2022. https://zenodo.org/records/6066166 (DOI 10.5281/zenodo.6066166).

Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/),
as stated on the Zenodo record. This mirror is redistributed under the same licence. All credit
for the data goes to the authors above. No file has been modified.

This mirror exists because Zenodo blocks some automated link checkers. Download from Zenodo if
you can.

## Files (`data/`)

| File | Contents (from the Zenodo record's description) |
|---|---|
| `NMR_pure_spectrum_2ClBA.npy` | Pure-component spectrum of 2-chlorobenzoic acid (2ClBA) |
| `NMR_pure_spectrum_3N-2ClBA.npy` | Pure-component spectrum of 2-chloro-3-nitrobenzoic acid (3N-2ClBA) |
| `NMR_pure_spectrum_5N-2ClBA.npy` | Pure-component spectrum of 2-chloro-5-nitrobenzoic acid (5N-2ClBA) |
| `NMR_experimental_mixtures_set.npy` | Spectra of prepared static mixtures, with reference concentrations |
| `NMR_dynamic_set.npy` | Spectra from a flow run with dynamically changing composition, with reference concentrations |

Each file is a NumPy array of 1151 values per spectrum:
- entries 1-3 are the reference concentrations of 2ClBA, 3N-2ClBA and 5N-2ClBA in mol/L;
- entry 4 is a flag column;
- entries 5-1151 are the 1147 spectral intensities.

The three pure-component files are single 1-D arrays of shape (1151,), float32.
`NMR_experimental_mixtures_set.npy` is (1198, 1151) and `NMR_dynamic_set.npy` is (1506, 1151),
both float64, one spectrum per row.

Check the files after cloning:

```bash
sha256sum -c SHA256SUMS
```

Zenodo holds eight further files (UV/vis, data-fusion and process-run sets) that are not mirrored here.
