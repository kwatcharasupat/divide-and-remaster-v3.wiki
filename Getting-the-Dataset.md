## Download Links

DnR v3 variants are available via Zenodo (preferred) and a Netflix mirror. See below for links.

### Zenodo

| Variant | Variant Code | Train Audio | Val Audio, Test, Audio, and Metadata |
| :-- | :-- | :-- | :-- |
| Multilingual | multi | TBA | [[Zenodo]](https://zenodo.org/records/12658755) |
| English | eng | TBA  | TBA |
| German | deu | TBA  | TBA |
| Faroese | fao | TBA  | TBA |
| French | fra | TBA  | TBA |
| Spanish | spa | TBA  | [[Zenodo]](https://zenodo.org/records/12659840) |
| Chinese | cmn |  TBA|  TBA  |


| Variant | Variant Code | Test Audio, and Metadata |
| :-- | :-- | :-- | 
| Basque | eus | [[Zenodo]](https://zenodo.org/records/12659875) |
| Japanese | jpn |  [[Zenodo]](https://zenodo.org/records/12702446) |
| Indo-Aryan | inc | [[Zenodo]](https://zenodo.org/records/12702448) |
| Dravidian | dra |   [[Zenodo]](https://zenodo.org/records/12659906) |
| Bantu | bnt |N/A |  [[Zenodo]](https://zenodo.org/records/12659569) |
| Yoruba | yor |  N/A|  [[Zenodo]](https://zenodo.org/records/12659887) |

### Netflix Mirror

| Variant | Variant Code | Train Audio | Val Audio, Test, Audio, and Metadata |
| :-- | :-- | :-- | :-- |
| Multilingual | multi | [[AWS]](https://nflx-divideandremasterv3-public-dmz-prod-us-west-2.s3.us-west-2.amazonaws.com/dnr-v3-compressed/multi/dnr-v3-multi-audio.train.tar.gz) | TBA |
| English | eng | TBA  | TBA |
| German | deu | TBA  | TBA |
| Faroese | fao | TBA  | TBA |
| French | fra | TBA  | TBA |
| Spanish | spa | TBA  | TBA |
| Chinese | cmn |  TBA|  TBA  |


| Variant | Variant Code | Test Audio, and Metadata |
| :-- | :-- | :-- | 
| Basque | eus | [[Zenodo]](https://zenodo.org/records/12659875) |
| Japanese | jpn |  [[Zenodo]](https://zenodo.org/records/12702446) |
| Indo-Aryan | inc | [[Zenodo]](https://zenodo.org/records/12702448) |
| Dravidian | dra |   [[Zenodo]](https://zenodo.org/records/12659906) |
| Bantu | bnt |N/A |  [[Zenodo]](https://zenodo.org/records/12659569) |
| Yoruba | yor |  N/A|  [[Zenodo]](https://zenodo.org/records/12659887) |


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

