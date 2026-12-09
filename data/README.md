# Data dictionary

Data for *Occurrence of volatile phenols in retail samples of North American kombucha
and factors that influence their formation during primary fermentation*. Methods are
described in the paper; this file describes the columns.

All files are comma-separated. Empty cells are missing values (NA).

## Volatile phenols (VPs)

| Code | Compound | LOD (µg/L) | LOQ (µg/L) |
|---|---|---|---|
| `4EG` | 4-ethylguaiacol | 0.21 | 0.70 |
| `4EP` | 4-ethylphenol | 0.65 | 2.18 |
| `4VG` | 4-vinylguaiacol | 1.79 | 5.98 |
| `4VP` | 4-vinylphenol | 0.15 | 0.51 |

## `retail_survey.csv`

One row per retail kombucha product (56 products).

| Column | Description |
|---|---|
| `Sample_ID` | Product code. The letters before the hyphen identify the producer. |
| `Category` | `Soft` or `Hard` kombucha, as sold |
| `4EG`, `4EP`, `4VG`, `4VP` | Concentration (µg/L). 0 = not detected. |

## Fermentation experiment files

Sweetened tea was fermented with *Komagataeibacter intermedius* plus one or two yeasts,
with or without added hydroxycinnamic acids (HCA). There were three replicate vessels per
treatment, and fermentation lasted 14 days.

**Exclusions.** In one replicate of ZK+ (rep 1) and one of MK+ (rep 3), *Brettanomyces*
was detected although it had not been inoculated (confirmed by colony and cell morphology).
These replicates are included at day 0 only. Those two treatments therefore have two
replicates from day 7 onward.

### Columns shared by all fermentation files

| Column | Description |
|---|---|
| `Sample` | Treatment code: yeast(s) + `K` (*Komagataeibacter*), with `+` for added HCA. For example, `BZK+` = *Brettanomyces* + *Zygosaccharomyces* + *Komagataeibacter*, with HCA. |
| `Rep` | Replicate vessel (1–3) |
| `Yeast` | Yeast inoculum: `B` = *Brettanomyces bruxellensis* (Bb), `Z` = *Zygosaccharomyces bisporus* (Zb), `M` = *Meyerozyma guilliermondii* (Mg), `BZ` = Bb + Zb, `MZ` = Mg + Zb |
| `Zygosaccharomyces`, `Brettanomyces`, `Meyerozyma` | Whether that yeast was inoculated (`yes` / `no`) |
| `HCA` | Hydroxycinnamic acids added (`yes` / `no`) |

### `ferment_cfu.csv`

Plate counts on days 0, 7 and 14. The pellicle (solid phase) was not sampled on day 7.

| Column | Description |
|---|---|
| `Type` | `LIQUID` (log₁₀ CFU/mL) or `SOLID` pellicle (log₁₀ CFU/g) |
| `Day` | Day of fermentation |
| `K_LOG` | *Komagataeibacter* (log₁₀ CFU) |
| `B_LOG` | *Brettanomyces* (log₁₀ CFU). Empty if not inoculated. |
| `M_LOG` | *Meyerozyma* (log₁₀ CFU). Empty if not inoculated or below the detection limit. |
| `Z_LOG` | *Zygosaccharomyces* (log₁₀ CFU). Empty if not inoculated. |
| `M_below_LOD` | `TRUE` if *Meyerozyma* was below the detection limit (200 CFU/mL, 2.3 log₁₀); empty if not inoculated |

### `ferment_ph.csv`

| Column | Description |
|---|---|
| `Day` | Day of fermentation (0, 3, 7, 10, 14). On days 0 and 3, one randomly chosen replicate per treatment was measured. |
| `pH` | pH of the liquid |

### `ferment_pellicle_weight.csv`

| Column | Description |
|---|---|
| `Weight` | Pellicle weight at the end of fermentation (g) |

### `ferment_vp.csv`

VPs in the liquid at day 14 (µg/L), one row per vessel. Values below the LOD are set
to LOD/2.

| Column | Description |
|---|---|
| `4EG`, `4EP`, `4VG`, `4VP` | Concentration (µg/L) |
