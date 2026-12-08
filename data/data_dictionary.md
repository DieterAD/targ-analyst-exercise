# Data dictionary

## registry.csv (our registry, one row per patient)
| Column | Meaning | Values |
|---|---|---|
| `record_id` | Our patient ID | R001–R040 |
| `site` | Transplant center | UCSF, Mayo, Emory |
| `mrn` | Medical record number | 8 digits, may start with zeros |
| `tx_date` | Transplant date | YYYY-MM-DD |
| `age` | Age at transplant | years |
| `donor_type` | Type of liver donor | coded: **1** = brain death, **2** = cardiac death, **3** = living donor |

## site_upload.csv (file sent by a site)
| Column | Meaning | Values |
|---|---|---|
| `mrn` | Medical record number | 10 digits written as `00-0000-0000` |
| `crrt`, `dialysis` | Kidney support flags | not used in this exercise |
| `age` | Age at transplant | years |
| `donor_type` | Type of liver donor | words: `BrainDeath`, `CardiacDeath`, `LivingDonor`, `DeceasedDonor` |
| `creatinine_72h` | Blood creatinine 72 hours after transplant (kidney function) | mg/dL; normal about 0.6–1.2 |
| `fibrinogen_preop` | Blood fibrinogen before surgery (a clotting protein) | mg/dL; normal about 200–400 |

`creatinine_72h` and `fibrinogen_preop` exist only in the site file. Our registry does not hold them.

## What the donor types mean
A liver for transplant comes from one of two kinds of donor.

- **Living donor** (registry code 3, site word `LivingDonor`). A healthy living person, often a relative, gives part of their liver.
- **Deceased donor.** The donor has died. Death is declared in one of two ways, and we record which:
  - **Brain death** (registry code 1, site word `BrainDeath`). Death is declared because all brain function has stopped permanently. A breathing machine keeps oxygen flowing, so the heart is still beating when the organs are recovered.
  - **Cardiac death** (registry code 2, site word `CardiacDeath`), also called donation after circulatory death. Death is declared after life support is withdrawn and the heart stops.
  - The site may write `DeceasedDonor` when it knows the donor had died but does not say which of the two ways. Our registry has no code for this.

## Task B files
| File | Column | Meaning |
|---|---|---|
| `redcap_extract.csv` | `id` | Record ID, numbered by each center (not unique across centers) |
| | `sata_id_center` | Transplant center |
| | `month_year` | True month of the transplant (YYYY-MM) |
| | `sata_id_casedate` | Transplant date, shifted by a random amount up to ±60 days for privacy. Each site applies the shift when it prepares its data for export. |
| | `sata_p_gender` | 0 = male, 1 = female |
| | `sata_p_meldna` | MELD score |
| `srtr_txli.csv` | `id`, `sata_id_center` | As above |
| | `can_gender` | M / F |
| | `can_last_srtr_lab_meld` | 6200 + MELD score; values outside 6206–6240 are status codes, not scores |
