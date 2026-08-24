# Dataset (not in git)

The notebook expects the Lin *et al.* Hong Kong rooftop PV dump here:

```
solar_data/Dataset/Metadata/
solar_data/Dataset/Time series dataset/
```

## Download

1. Get the Dryad package: [doi:10.5061/dryad.m37pvmd99](https://doi.org/10.5061/dryad.m37pvmd99)  
   (~296 MB zip, ~1 GB uncompressed).
2. Unzip it so that `Dataset/` sits inside this `solar_data/` folder.

If the zip expands to a nested folder such as `doi_10_5061_dryad_…/Dataset/`, move or symlink that `Dataset` directory to `solar_data/Dataset`.

The notebook uses `DATA_DIR = Path.cwd() / "solar_data" / "Dataset"` and makes no network requests. Open it from the **repository root**.

## Citation

Lin, Z., Zhou, Q., Wang, Z., Wang, C., Bookhart, D. B., & Leung-Shea, M. (2024).
A high-resolution three-year dataset supporting rooftop photovoltaics (PV) generation analytics [Dataset].
Dryad. https://doi.org/10.5061/dryad.m37pvmd99

Paper: Lin *et al.*, *Scientific Data* **12**, 63 (2025). https://doi.org/10.1038/s41597-025-04397-y

Dryad publishes the files under CC0. Cite the dataset (and paper) if you reuse them.
