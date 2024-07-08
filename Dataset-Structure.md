
## Dataset Structure

```
.
└── multi/
    ├── audio/
    │   ├── train/
    │   │   └── {clip-id}/
    │   │       ├── speech.flac
    │   │       ├── music.flac
    │   │       ├── sfx.flac
    │   │       ├── sfx_fg.flac
    │   │       ├── sfx_bg.flac
    │   │       └── mixture.flac
    │   ├── val/
    │   │   └── {clip-id}/
    │   │       └── ...
    │   └── test/
    │       └── {clip-id}/
    │           └── ...
    ├── manifest/
    │   ├── train/
    │   │   └── {clip-id}/
    │   │       ├── speech.csv
    │   │       ├── music.csv
    │   │       ├── sfx_fg.csv
    │   │       └── sfx_bg.csv
    │   ├── val/
    │   │   └── {clip-id}/
    │   │       └── ...
    │   └── test/
    │       └── {clip-id}/
    │           └── ...
    └── audio_metadata/
        ├── train/
        │   └── {clip-id}.csv
        ├── val/
        │   └── {clip-id}.csv
        └── test/
            └── {clip-id}.csv
```

