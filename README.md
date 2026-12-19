# Android Device Specifications — 1,000 Reference Records and 3 Detailed Samples

A free sample for Android model matching, compatibility testing, and hardware data exploration. It contains 1,000 Android device reference records and three detailed sample reports from SpecDeviceInfo.

## Files

| File | Contents |
| --- | --- |
| `dataset-files/reference_1000.csv` | 20 distinct brand–model pairs from each of 50 brands, with specification fields such as SoC or platform, RAM, display resolution, and reported Android API information. |
| `dataset-files/deep_samples_3.json` | Three detailed reports with selected build, hardware, sensor, codec, display, storage, and GPU fields. |
| `dataset-files/deep_summary_3.csv` | A flat summary of the three detailed reports. |
| `dataset-files/FIELD-DICTIONARY.md` | Field definitions, source notes, and sampling method. |
| `dataset-files/manifest.json` | Record counts, coverage, and missing values by field. |
| `explore_android_devices.ipynb` | A Python notebook with an example analysis. |

```python
import pandas as pd

devices = pd.read_csv("dataset-files/reference_1000.csv", dtype="string")
print(devices["soc_or_platform"].value_counts().head(10))
```

The reference sample balances brand coverage and favors varied platforms and Android API values. It is intentionally balanced and should not be used to estimate market share. These fields come from device reports and may be missing or inconsistent.

## Full datasets

- [Download options for the 124,973-record Android device reference archive](https://specdeviceinfo.com/search/?utm_source=github&utm_medium=referral&utm_campaign=android_device_sample)
- [547 detailed Android device reports and purchase options](https://specdeviceinfo.com/dataset/?utm_source=github&utm_medium=referral&utm_campaign=android_device_sample)

## Source and reuse

The reference sample comes from the SpecDeviceInfo reference catalog. The detailed records are derived from the free examples on the SpecDeviceInfo dataset page.
