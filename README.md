# ctsim: synthetic CT generation with XCIST

`ctsim` generates **simulated** CT DICOM series from anatomical phantoms using
[XCIST / gecatsim](https://github.com/xcist/main), the GE HealthCare X-ray CT
simulation toolkit. X-ray physics is simulated (polychromatic spectrum, bowtie,
detector response, quantum and electronic noise) and the image is reconstructed
with XCIST's FDK. Phantoms are not voxelized straight into images.

It targets two studies:

| Study | Phantom source | Anatomy |
|---|---|---|
| **Dental / maxillofacial** | 3D Slicer sample CBCT *PreDentalSurgery* (0.5 mm), converted to XCIST materials | skull, maxilla, mandible, teeth incl. roots, nasal cavity, sinuses, orbits, C1–C3 |
| **Upper thorax** | Official XCIST voxel phantom *Adult_Male_50percentile_Chest* (XCAT-derived, 0.25 mm) | clavicles, ribs, sternum, upper thoracic spine, lung apices, trachea, mediastinum, soft tissue |

Each anatomy has a **baseline phantom**. New cases are made by inserting
**anomalies** (lesions, implants, extractions, …) into that phantom *before* the
X-ray simulation, so their CT appearance comes from the physics.

> ⚠️ **Synthetic data.** All output is simulated from computational phantoms. It is
> not a clinical acquisition and is not for diagnostic use. Every DICOM file says so
> (`ImageType=DERIVED\SECONDARY`, `PatientName=SYNTHETIC^…`, `ImageComments`).

> 🚧 **Status: prototype. The DICOM path works; physics validation is open.** See [DEVLOG.md](DEVLOG.md).
> The pipeline runs end-to-end and writes DICOM that passes all metadata, geometry
> and round-trip checks. The first dental run shows **inter-material
> misregistration** in the reconstruction (embossed edges), so the HU accuracy
> checks currently fail. Fixing this is the next task (DEVLOG open issue #1).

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
to all cores. The GPU is not used: XCIST's projector and FDK are CPU code.

## 2. Get the source anatomy

```bash
.venv/bin/python phantom/fetch_source_data.py dental     # ~20 MB, SHA-256 verified
.venv/bin/python phantom/fetch_source_data.py thorax     # ~69 MB zip -> 6.5 GB (skip if you have it)
```

`configs/thorax.json → baseline.source` points at the local copy
`~/programming/datasets/medical/phantoms-voxelised/Adult_Male_50percentile_Chest_Phantom_1700x1050x900/…json`.
Change it if you use the downloaded copy instead. Baseline phantoms are built
automatically on first use and cached in `phantom/<anatomy>_baseline/`.

## 3. Generate

```bash
.venv/bin/python generate_dental_ct.py --quick          # smoke test: 1 segment through the teeth (~5 min)
.venv/bin/python generate_dental_ct.py                  # full 144 mm, 0.5 mm slices (6 segments)
.venv/bin/python generate_thorax_ct.py --quick          # 1 segment at the clavicles
.venv/bin/python generate_thorax_ct.py                  # full 128 mm, 1.0 mm slices (4 segments, ~30 min)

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
  .venv/bin/python tools/make_slicer_views.py wholebody  --src ~/programming/datasets/medical/phantoms-voxelised/Voxelized_mesh50XCAT_WholeBody/VoxWholeBody_658x280x1764.h33
  .venv/bin/python tools/make_slicer_views.py xcistchest --src ~/programming/datasets/medical/phantoms-voxelised/Adult_Male_50percentile_Chest_Phantom_1700x1050x900/adult_male_50percentile_chest.json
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
generate_dental_ct.py / generate_thorax_ct.py   entry points
ctsim/          phantom.py (XCIST voxel-phantom I/O), build_thorax.py, build_dental.py,
                anomalies.py, xcist_sim.py (segments + FDK), calibration.py (HU),
                dicom_export.py, validate.py, pipeline.py
configs/        XCIST .cfg files (Scanner/Protocol/Physics/Recon × dental/thorax),
                dental.json / thorax.json (pipeline), anomalies/*.json
phantom/        fetch_source_data.py, materials/ (tooth_enamel, tooth_dentin),
                <anatomy>_baseline/ (generated), downloads/ (not in git)
tools/          make_slicer_views.py, test_offset_convention.py
output/         generated cases (not in git)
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
**[DEVLOG.md](DEVLOG.md)** (what was done, what failed, what's open).

## Licences / attribution
* XCIST / gecatsim and the chest phantom: © GE HealthCare, BSD-3-Clause.
* The XCAT anatomy underlying the XCIST chest phantom: Duke University (Segars et al.).
* PreDentalSurgery CBCT: 3D Slicer sample data (SlicerTestingData). Not redistributed here.
* Source data is downloaded by the user and never committed to this repo.
