# Preparing data
Go to the root directory `demint`.

## Download audio from YouTube

### Way 1
**Download audio file**

```
python app/audio_downloader.py

required arguments:
    --url {url_from_youtube}

optional arguments:
    --name {name_output_file_without_extension}
```

### Way 2
**Download video file**
```
python app/video_downloader.py

required arguments:
    --url {url_from_youtube}

optional arguments:
    --name {name_output_file_without_extension}
```

**Extract audio**
```
python app/extract_audio.py
```

**Create cache files**

`bash run_pipeline.sh`

**Run application**

`bash run_app.sh {optional: speaker_name}`

**Clean the cache files**

`bash clean_cache.sh`