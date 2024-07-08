## Download Links

DnR v3 variants are available via Zenodo. See below for links.

| Variant | Variant Code | Size | Link |
| -- | -- | -- | -- |
| Multilingual | multi | TBA |
| English | eng | TBA |
| German | deu | TBA |
| Faroese | fao | TBA |
| French | fra | TBA |
| Spanish | spa |  TBA|
| Chinese | cmn |  TBA|
| Basque | eus |  TBA|
| Japanese | jpn |  TBA|
| Indo-Aryan | inc |  TBA|
| Dravidian | dra |  TBA|
| Bantu | bnt | TBA |
| Yoruba | yor |  TBA|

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

