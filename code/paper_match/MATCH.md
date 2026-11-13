# Paper/report match of this deposit

- Repository record: Raible, Sophie (first author) (2026). The MULtiple PAradigms (MULPA) dataset. https://doi.org/10.5281/zenodo.23163739
- Association: no-paper (data statement: Zenodo record of the MULPA dataset (this release), described by the bioRxiv preprint / deposit ReferencesAndLinks doi:10.5281/zenodo.23163739, z [...]; N: 57 participants / deposit 57 sub-* folders; task: emotion, visual, motoraction, motorimagery, motorimageryfreqchange, music, restingstate / deposit same 7 task labels; device: two cascaded NIRSport2, 32 sources, 28 + 32 short detectors, 12.6 Hz / deposit NIRSport2, 32 src, 60 det, 268 channels (134 pairs, 64 short rows), 12.60 [...]; authors: Raible S., Pereira J., ... Sorger B. (Maastricht University) / deposit same author list).
- Checked against commit 711d7b22a9e0 of this dataset.
- Licence of the copy used: CC-BY-NC.
- Quotes are verbatim from the paper/report; quotes that the privacy screen flags are withheld (source/page kept).
- Verdicts: agree = same value; fill = stated by the paper/report, missing in the deposit; disagree = different value (the data are kept; see README Known issues).

| fact | deposit value | paper value | verdict | quote | source/page |
| --- | --- | --- | --- | --- | --- |
| device.make | NIRx Medizintechnik GmbH | NIRx | agree | "fNIRS data were acquired using two cascaded NIRx NIRSport2 systems and Aurora 2023.9.3 (NIRx Medical Technologies, Berlin, Germany)." | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8 |
| device.model | NIRSport2 | NIRSport2 | agree (note: two cascaded NIRSport2 systems, Aurora 2023.9.3) | "fNIRS data were acquired using two cascaded NIRx NIRSport2 systems" | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8 |
| device.wavelengths_nm | 760, 850 | 760, 850 | agree | "Thirty-two light-emitting diode (LED) sources (λ1 = 760 nm; λ2 = 850 nm)" | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8 |
| device.sampling_rate_hz | 12.6008 | 12.6 | agree | "Data were sampled at 12.6 Hz." | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8 |
| placement.n_sources | 32 | 32 | agree | "Thirty-two light-emitting diode (LED) sources (λ1 = 760 nm; λ2 = 850 nm), 28 silicon photodiode (SiPD) detectors, and 32 short-distance detectors were placed on the cap" | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8 |
| placement.n_detectors | 60 | 28 | disagree (note: 28 long-distance detectors plus 32 short-distance detectors (60 detector optodes in total)) | "28 silicon photodiode (SiPD) detectors, and 32 short-distance detectors were placed on the cap with near-whole-head coverage" | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8 |
| placement.n_channels | 134 | 102 | disagree (note: 102 long + 32 short = 134 channels) | "This configuration resulted in 102 regular and 32 short-separation channels (134 channels in total)." | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8 |
| placement.holder | not stated | cap (near-whole-head coverage) | fill | "were placed on the cap with near-whole-head coverage" | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8 |
| placement.regions | not stated | near-whole-head coverage | fill | "were placed on the cap with near-whole-head coverage" | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8 |
| device.short_separation | yes | yes | agree | "This configuration resulted in 102 regular and 32 short-separation channels (134 channels in total)." | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8 |
| device.n_short | 64 | 32 | disagree | "This configuration resulted in 102 regular and 32 short-separation channels (134 channels in total)." | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 8 |
| participants.n | 57 | 57 | agree (note: the first 22 participants meet the record's data-quality and completeness criteria) | "as well as extensive physiological measurements, for N = 57 participants" | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 5 |
| ethics (committee; protocol) | n/a | Ethics Review Committee Psychology and Neuroscience at Maastricht University, the Netherlands; ERCPN-255_99_07_2022 | stated | "Ethical approval for data collection was obtained from the Ethics Review Committee Psychology and Neuroscience at Maastricht University, the Netherlands (ERCPN-255_99_07_2022)." "Ethics Review Committee Psychology and Neuroscience at Maastricht University, the Netherlands (ERCPN-255_99_07_2022)" | doi:10.5281/zenodo.23163739, record > description (Abstract), paragraph 24 |
