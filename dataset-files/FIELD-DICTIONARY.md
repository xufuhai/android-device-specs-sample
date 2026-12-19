# Field dictionary

| Reference CSV field | Meaning |
| --- | --- |
| sample_id | Row label assigned for this release. |
| brand | Normalized brand label from the reference catalog. |
| model | Reported model string used to identify the brand–model pair within the sample. |
| model_name | Display or marketing name when supplied, otherwise the model string. |
| manufacturer | Manufacturer value from the device report. |
| soc_or_platform | Reported SoC or, if absent, the reported platform. |
| android_api_reported | Original Android release/API text supplied by the report. |
| ram | Reported memory text, with units when available. |
| display_resolution | Reported resolution string. |
| cpu_cores | Reported CPU core-count text. |
| gpu_model | Reported GPU model. |

Blank cells indicate unavailable or omitted source values. The sample covers 20 distinct brand–model pairs for each of 50 brands. Platform and reported Android version diversity influenced selection, so counts do not estimate market share.

The detailed JSON retains selected structured fields from three free reports hosted by SpecDeviceInfo. The release uses fresh sample IDs and omits report hashes, report time ranges, locale, raw CPU dumps, full build fingerprints, and unrestricted operating-system properties.

Reference provenance: [Device Info HW public device reports](https://deviceinfohw.ru/devices/) normalized by [SpecDeviceInfo](https://specdeviceinfo.com/). Detailed reports: [SpecDeviceInfo sample page](https://specdeviceinfo.com/dataset/).
