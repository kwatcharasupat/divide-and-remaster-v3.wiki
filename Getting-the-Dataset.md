## Download Links

DnR v3 variants are available via Zenodo. See below for links.

| Variant | Variant Code | Links |
| -- | -- | -- |
| Multilingual | multi | [train (coming soon)] [[val, test, & metadata]](https://zenodo.org/records/12658755) |
| English | eng | [train (coming soon)] [val, test, & metadata (coming soon)] |
| German | deu | [train (coming soon)] [val, test, & metadata (coming soon)] |
| Faroese | fao | [train (coming soon)] [val, test, & metadata (coming soon)] |
| French | fra | [train (coming soon)] [val, test, & metadata (coming soon)] |
| Spanish | spa | [train (coming soon)] [[val, test, & metadata]](https://zenodo.org/records/12659840) |
| Chinese | cmn |  [train (coming soon)] [val, test, & metadata (coming soon)]  |
| Basque | eus |  [[test & metadata]](https://zenodo.org/records/12659875) |
| Japanese | jpn |  [test & metadata (coming soon)] |
| Indo-Aryan | inc |  [test & metadata (coming soon)] |
| Dravidian | dra |  [test & metadata (coming soon)] |
| Bantu | bnt | [[test & metadata]](https://zenodo.org/records/12659569) |
| Yoruba | yor |  [test & metadata (coming soon)] |

## Extracting


```bash

export DNR_V3_ROOT="{path to your desired Dnr v3 folder}"
export VARIANT="{variant-code}"

mkdir -p $DNR_V3_ROOT
cd $DNR_V3_ROOT

tar -xvf "dnr-v3-$VARIANT-metadata.tar.gz"
tar -xvf "dnr-v3-$VARIANT-audio.train.tar.gz"
tar -xvf "dnr-v3-$VARIANT-audio.val.tar.gz"
tar -xvf "dnr-v3-$VARIANT-audio.test.tar.gz"
```

