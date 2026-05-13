# Processing non-Orbitrap LCMS data with Asari and Pixi

This tutorial shows a compact Asari workflow for centroid LCMS mzML data. It uses [Pixi](https://pixi.sh/) for the software environment, a public mzML example dataset, a JSON parameter file for non-Orbitrap settings, and the Asari dashboard for result inspection.

The commands assume macOS or Linux. Windows users can follow the same workflow in PowerShell with small path syntax changes.

## 1. Install Pixi and Asari

Install Pixi using the [Pixi installation guide](https://pixi.sh/latest/installation/):

```bash
curl -fsSL https://pixi.sh/install.sh | sh
```

Restart the terminal or source your shell startup file so `pixi` is on `PATH`.

Create a project directory, enter it, and initialize Pixi:

```bash
mkdir -p asari-lcms-tutorial
cd asari-lcms-tutorial
pixi init --channel conda-forge
```

Pin Python 3.11, install the dashboard libraries, and install Asari from PyPI:

```bash
pixi add "python=3.11.*"
pixi add pandas matplotlib panel holoviews hvplot bokeh
pixi add --pypi asari-metabolomics
```

Check the install:

```bash
pixi run asari -h
pixi run python -c "import panel, holoviews, hvplot.pandas, bokeh; print('dashboard libraries ok')"
```

## 2. Download example mzML data

This tutorial uses `MT02Dataset.zip` from the public `shuzhao-li-lab/data` repository. It contains centroid mzML files that are small enough for a tutorial run.

```bash
mkdir -p data
curl -L -o data/MT02Dataset.zip \
  "https://raw.githubusercontent.com/shuzhao-li-lab/data/main/data/MT02Dataset.zip"
unzip -q data/MT02Dataset.zip -d data
find data/MT02Dataset -name "*.mzML" | sort
```

Asari expects centroid mzML files and reads files with `.mzML` in the file name. If your data are mzXML or vendor raw files, convert them first; see the appendix.

## 3. Create the parameter file

Create a file named `non_orbitrap_lcms_parameters.json` with this content:

```json
{
  "project_name": "non_orbitrap_lcms",
  "mode": "pos",
  "workflow": "LC",
  "mz_tolerance_ppm": 3,
  "min_peak_height": 500,
  "min_intensity_threshold": 100,
  "min_prominence_threshold": 250,
  "cal_min_peak_height": 10000,
  "database_mode": "ondisk",
  "anno": true
}
```

The main values to revisit for your own data are:

- `mode`: use `pos` or `neg`.
- `mz_tolerance_ppm`: match this to the mass accuracy of the instrument and centroiding quality.
- `min_peak_height`, `min_intensity_threshold`, and `min_prominence_threshold`: lower these for lower-intensity data and raise them if noise is being called as signal.
- `cal_min_peak_height`: minimum peak height for retention-time calibration landmarks.
- `database_mode`: `ondisk` is used here because some Asari versions can fail in the small-study in-memory path.
- `anno`: keep this `true` for the tutorial. In Asari 1.16.6, the dashboard files are exported on the annotation path.

Current Asari recalculates `min_prominence_threshold` as `0.33 * min_peak_height` and `cal_min_peak_height` as `10 * min_peak_height` after reading the parameter file unless those two values are supplied on the command line. For this tutorial, add those two command-line overrides during processing.

## 4. Inspect one file

Run `asari analyze` on one mzML file before processing the whole folder:

```bash
pixi run asari analyze \
  --input data/MT02Dataset/batch14_MT_20210808_005.mzML \
  --parameters non_orbitrap_lcms_parameters.json
```

Use the output to sanity-check ion mode, retention time range, m/z range, mass tracks, isotope landmarks, and estimated mass accuracy.

## 5. Process the dataset

Run Asari:

```bash
pixi run asari process \
  --input data/MT02Dataset \
  --output asari_run \
  --parameters non_orbitrap_lcms_parameters.json \
  --min_prominence_threshold 250 \
  --cal_min_peak_height 10000 \
  --anno True
```

Asari appends the project name and timestamp to the output prefix. Use an output prefix that does not contain the `project_name` value; otherwise some Asari versions skip creating internal output folders. Rename the generated folder once so the rest of the tutorial can use a stable result directory:

```bash
mv asari_run_non_orbitrap_lcms_* asari_non_orbitrap_lcms_results
```

If a run is interrupted, remove the partial output before running Asari again:

```bash
rm -rf asari_run_non_orbitrap_lcms_* asari_non_orbitrap_lcms_results
```

If processing finished but `asari viz` reports that `export/cmap.pickle` is missing, remove the result directory and rerun the processing command with `--anno True`. The dashboard requires both `export/cmap.pickle` and `export/epd.pickle`.

Important outputs in `asari_non_orbitrap_lcms_results`:

- `preferred_Feature_table.tsv`: recommended table for downstream analysis.
- `export/full_Feature_table.tsv`: less filtered feature table.
- `project.json`: parameters, project metadata, and processing record.
- `Feature_annotation.tsv` and `Annotated_empiricalCompounds.json`: default MS1 annotation output.
- `export/cmap.pickle` and `export/epd.pickle`: internal dashboard files. Do not load pickle files from untrusted sources.

## 6. Visualize the results

Launch the Asari dashboard:

```bash
pixi run asari viz --input asari_non_orbitrap_lcms_results
```

The dashboard opens a local browser view. Use `Control-C` in the terminal to stop it.

Useful checks:

- Feature m/z distribution: expected mass range coverage and obvious gaps.
- Feature distribution by retention time: features across the LC gradient rather than only injection or wash regions.
- Signal-to-noise ratio: whether preferred features have acceptable SNR.
- Peak shape: whether many features have poor shape.
- Chromatographic selectivity: low values can indicate overlapping or poorly resolved chromatographic features.
- Retention Time Alignment: large systematic deviations suggest checking chromatography stability, reference selection, and `cal_min_peak_height`.
- Feature browser and m/z browser: inspect individual features, peak boundaries, SNR, shape, and cSelectivity.

If Asari prints `Error loading Dashboard, likely missing libraries.`, install the dashboard stack and re-run the import check:

```bash
pixi add panel holoviews hvplot bokeh
pixi run python -c "import panel, holoviews, hvplot.pandas, bokeh; print('dashboard libraries ok')"
```

## Appendix A. mzXML or raw data conversion

`msconvert` is not installed by default on most computers. It comes from ProteoWizard. If you need conversion, add ProteoWizard to the Pixi workspace:

```bash
pixi workspace channel add bioconda
pixi add proteowizard
pixi run msconvert --help
```

Convert mzXML files to mzML:

```bash
mkdir -p data/mzML
pixi run msconvert data/mzXML/*.mzXML \
  --mzML \
  --filter "peakPicking true 1-" \
  --outdir data/mzML
```

Convert Thermo `.raw` files to mzML:

```bash
mkdir -p data/mzML
pixi run msconvert data/raw/*.raw \
  --mzML \
  --filter "peakPicking true 1-" \
  --outdir data/mzML
```

After conversion, use the folder containing the `.mzML` files as the Asari `--input`.

## Appendix B. Optional feature-table checks

For quick manual checks, open:

- `asari_non_orbitrap_lcms_results/preferred_Feature_table.tsv`
- `asari_non_orbitrap_lcms_results/export/full_Feature_table.tsv`
- `asari_non_orbitrap_lcms_results/project.json`

Useful columns in the feature table include `mz`, `rtime`, `peak_area`, `snr`, `cSelectivity`, `goodness_fitting`, and `detection_counts`. The sample columns contain per-sample peak areas.

## References

- Pixi: https://pixi.sh/
- Pixi installation guide: https://pixi.sh/latest/installation/
- Pixi PyPI dependencies: https://pixi.sh/dev/reference/cli/pixi/add/
- Asari on PyPI: https://pypi.org/project/asari-metabolomics/
- Public Asari example data: https://github.com/shuzhao-li-lab/data/tree/main/data
- ProteoWizard package on Bioconda: https://bioconda.github.io/recipes/proteowizard/README.html
