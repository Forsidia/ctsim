# ctsim: synthetic CT generation with XCIST

`ctsim` generates **simulated** CT DICOM series from anatomical phantoms using
[XCIST / gecatsim](https://github.com/xcist/main), the GE HealthCare X-ray CT
simulation toolkit. X-ray physics is simulated (polychromatic spectrum, bowtie,
detector response, quantum and electronic noise) and the image is reconstructed
with XCIST's FDK. Phantoms are not voxelized straight into images.

Phantom sources:

| Study | Phantom source | Anatomy | State |
|---|---|---|---|
| **Dental / maxillofacial** | 3D Slicer sample CBCT *PreDentalSurgery* (0.5 mm), converted to XCIST materials | skull, maxilla, mandible, teeth incl. roots (enamel/dentin), nasal cavity, sinuses, orbits, C1–C3 | active: dedicated phantom, keeps being improved |
| **Any body region** | [ICRP Publication 145](https://www.icrp.org/publication.asp?id=ICRP%20Publication%20145) adult male/female mesh phantoms (MRCP), voxelised on demand for a chosen region | head to toe, 187 organs/tissues with ICRP compositions and densities | active, new: first region = jaw (`configs/icrp_jaw.json`) |
| Upper thorax | Official XCIST voxel phantom *Adult_Male_50percentile_Chest* (XCAT-derived, 0.25 mm) | clavicles, ribs, upper spine, lungs, mediastinum | parked: code kept, generated files deleted; superseded by ICRP regions |

**Goal:** a 3D Slicer module where you place a box anywhere on the ICRP whole-body model and get a simulated CT of that box.

Each anatomy has a **baseline phantom**. New cases are made by inserting
**anomalies** (lesions, implants, extractions, …) into that phantom *before* the
X-ray simulation, so their CT appearance comes from the physics.

> ⚠️ **Synthetic data.** All output is simulated from computational phantoms. It is
> not a clinical acquisition and is not for diagnostic use. Every DICOM file says so
> (`ImageType=DERIVED\SECONDARY`, `PatientName=SYNTHETIC^…`, `ImageComments`).

> 🚧 **Status: prototype.** See [devlog/](devlog/README.md) for current status and open issues.
> The pipeline runs end-to-end and writes DICOM that passes all metadata, geometry
> and round-trip checks.
> * **Dental:** the quick run passes every validation check (r = 0.998 against ground truth).
> * **ICRP 145 (new):** the jaw region runs end to end. The phantom builds in about 2.5 min (16 cores),
>   geometry r = 0.990, and soft tissue and bone pass. Teeth read about 800 HU low (no beam-hardening
>   correction, open issue #3), and ICRP models the teeth as one solid block, so dental detail stays
>   with the dental phantom.
> * Thorax: parked. Its source dataset is no longer on disk; re-fetch it to regenerate.

---

## 1. Install (Ubuntu 26.04, Python 3.12)

```bash
sudo apt install build-essential git        # gcc/g++/make for XCIST's C library
cd ~/programming/ctsim
uv venv .venv --python 3.12                 # or: python3.12 -m venv .venv
uv pip install --python .venv/bin/python -r requirements.txt
# (without uv:  .venv/bin/pip install -r requirements.txt)
.venv/bin/python -c "import gecatsim, pydicom; print('ok')"
```

XCIST runs on the CPU. It uses `pthreads`, and ctsim sets `phantom.projectorNumThreads`
to all cores **minus 2**, so the desktop stays responsive. The ICRP voxeliser uses the same number of
worker processes. Override with `CTSIM_WORKERS=<n>`. The GPU is not used: XCIST's projector and FDK are CPU code.

## 2. Get the source anatomy

```bash
.venv/bin/python phantom/fetch_source_data.py dental     # ~20 MB, SHA-256 verified
.venv/bin/python phantom/fetch_source_data.py thorax     # ~69 MB zip -> 6.5 GB (only for the parked thorax study)
```

**ICRP 145** (free, 1.9 GB): download `https://www.icrp.org/docs/P145%20Electronic%20files.zip`, then
extract `Phantom_data/*` and `README.txt`. From `MC_examples/MRCP_PHITS.zip`, extract
`phantoms/*.material` into `mc/MC_examples/`; it holds the per-organ elemental compositions.
`configs/icrp_jaw.json → baseline.source` points at that folder
(`/run/media/shreyak/DATA/datasets/dicom/digital_phantoms_voxelized/ICRP145_MRCP`). The mesh is parsed
once (~10 s) and cached as `MRCP_AM_mesh_cache.npz`.

`configs/thorax.json → baseline.source` points at the local copy
`/run/media/shreyak/DATA/datasets/dicom/digital_phantoms_voxelized/Adult_Male_50percentile_Chest_Phantom_1700x1050x900/…json`.
Change it if you use the downloaded copy instead. Baseline phantoms are built
automatically on first use and cached in `phantom/<anatomy>_baseline/`.

## 3. Generate

```bash
.venv/bin/python generate_dental_ct.py --quick          # smoke test: 1 segment through the teeth (~5 min)
.venv/bin/python generate_dental_ct.py                  # full 144 mm, 0.5 mm slices (6 segments)
.venv/bin/python generate_icrp_ct.py --quick            # ICRP-AM jaw: 1 segment through the teeth
.venv/bin/python generate_icrp_ct.py                    # ICRP-AM jaw: 96 mm, 0.5 mm slices
.venv/bin/python generate_icrp_ct.py --config configs/<region>.json   # another ICRP region (copy icrp_jaw.json, change center_lps_mm / z_size_mm)
.venv/bin/python generate_thorax_ct.py --quick          # (parked) 1 segment at the clavicles

# anomaly cases
.venv/bin/python generate_thorax_ct.py --anomalies configs/anomalies/thorax_lung_nodule.json
.venv/bin/python generate_dental_ct.py --anomalies configs/anomalies/dental_implant_and_lesion.json
```

Each run writes to `output/<anatomy>/<case>/`:

| file | content |
|---|---|
| `DICOM/CT_0001.dcm …` | CT Image Storage series, int16, HU via RescaleIntercept −1024 |
| `metadata.json` | phantom provenance, XCIST parameters, calibration, timings |
| `validation_report.json` | every check with PASS/FAIL and numbers |
| `preview.png` | recon vs. ground truth (axial / coronal / sagittal) |
| `anomaly_labels.nrrd` | ground-truth anomaly mask on the CT grid (anomaly cases only) |
| `phantom/` | the XCIST phantom actually simulated (anomaly cases only) |

## 4. View in 3D Slicer

* **CT series:** *Add DICOM Data → Import* `output/<anatomy>/<case>/DICOM`, then *Load*.
  For bone, use *Volume Rendering* with the preset *CT-Bone*.
* **Anomaly masks:** drag `anomaly_labels.nrrd` into Slicer and tick *LabelMap*. It aligns with the DICOM.
* **Phantoms** (XCIST raw maps can't be opened by Slicer directly, since they have no header):
  ```bash
  .venv/bin/python tools/make_slicer_views.py baseline   --src phantom/icrp_jaw_baseline/icrp_jaw_baseline.json
  # older sources (views no longer used):
  .venv/bin/python tools/make_slicer_views.py wholebody  --src /run/media/shreyak/DATA/datasets/dicom/digital_phantoms_voxelized/Voxelized_mesh50XCAT_WholeBody/VoxWholeBody_658x280x1764.h33
  .venv/bin/python tools/make_slicer_views.py xcistchest --src /run/media/shreyak/DATA/datasets/dicom/digital_phantoms_voxelized/Adult_Male_50percentile_Chest_Phantom_1700x1050x900/adult_male_50percentile_chest.json
  .venv/bin/python tools/make_slicer_views.py baseline   --src phantom/dental_baseline/dental_baseline.json
  ```
  This writes `phantom/slicer_views/*.seg.nrrd` (named, coloured segments; use
  *Segmentations → Show 3D*) and `*_groundtruth_HU.nrrd` (pseudo-CT of a baseline).
  `wholebody` also writes `xcat_wholebody_pseudoCT_HU.nrrd`, a greyscale volume (nominal HU per
  label) to load together with the segmentation: a `.seg.nrrd` alone shows no image under *Volumes*.
  Drag and drop them into Slicer.

## 5. Anomalies

Spec format (full reference in `ctsim/anomalies.py`):

```json
{"case_name": "thorax_lung_nodule",
 "anomalies": [{"label": "nodule", "shape": "sphere", "center_ras_mm": [-60, 20, 30],
                "radius_mm": 6, "material": "ICRU_muscle_adult", "density": 1.0, "edge_mm": 0.5}]}
```

Shapes are `sphere`, `ellipsoid` (with rotation), `cylinder` and `box`. `material` is
any XCIST material file name, or `"air"` to remove tissue. **Coordinates:** open
`phantom/slicer_views/<anatomy>_baseline_groundtruth_HU.nrrd` (or a baseline DICOM)
in Slicer, hover over the target and copy the RAS value into `center_ras_mm`.
The exported DICOM uses the phantom frame, so the coordinates match.

## 6. Layout

```
generate_dental_ct.py / generate_icrp_ct.py / generate_thorax_ct.py   entry points
ctsim/          phantom.py (XCIST voxel-phantom I/O), build_dental.py, build_icrp.py +
                icrp_mesh.py (ICRP 145 mesh -> region voxel phantom), build_thorax.py,
                anomalies.py, xcist_sim.py (segments + FDK), calibration.py (HU),
                dicom_export.py, validate.py, pipeline.py
configs/        XCIST .cfg files (Scanner/Protocol/Physics/Recon × dental/thorax),
                dental.json / icrp_jaw.json / thorax.json (pipeline), anomalies/*.json
phantom/        fetch_source_data.py, materials/ (tooth_enamel, tooth_dentin),
                <anatomy>_baseline/ (generated), downloads/ (not in git)
tools/          make_slicer_views.py, test_offset_convention.py
output/         generated cases (not in git)
devlog/         engineering log, one file per day
```

## 7. Acquisition parameters

| | Dental | Thorax |
|---|---|---|
| geometry | 3rd-gen, SID 540 / SDD 950 mm | same |
| detector | 672 × 64, 0.34 × 0.50 mm @ iso | 900 × 64, 0.57 × 0.625 mm @ iso |
| tube | 120 kVp W, 3 mm Al, small bowtie, 150 mAs | 120 kVp W, 3 mm Al, large bowtie, 200 mAs |
| views / rotation | 984 | 984 |
| mode | step-and-shoot axial, 32 mm/segment | step-and-shoot axial, 40 mm/segment |
| recon | FDK, `bone` kernel, FOV 200 mm, 512², 0.5 mm slices | FDK, `standard`, FOV 420 mm, 512², 1.0 mm |
| HU | two-point (water/air) calibration on a simulated Ø160 mm water cylinder | Ø300 mm water cylinder |

More background is in **[LEARNING.md](LEARNING.md)** (how it works and why) and
**[devlog/](devlog/README.md)** (one file per day: what was done, what failed, what's open).

## Licences / attribution
* XCIST / gecatsim and the chest phantom: © GE HealthCare, BSD-3-Clause.
* The XCAT anatomy underlying the XCIST chest phantom: Duke University (Segars et al.).
* PreDentalSurgery CBCT: 3D Slicer sample data (SlicerTestingData). Not redistributed here.
* ICRP 145 mesh phantoms: © ICRP; ICRP, 2020, *Adult mesh-type reference computational phantoms*,
  ICRP Publication 145, Ann. ICRP 49(3). Not redistributed here.
* Source data is downloaded by the user and never committed to this repo.
