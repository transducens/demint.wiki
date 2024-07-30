# Preparing data
Go to the root directory `demint`.

## Download audio from YouTube

### Way 1
Download directly the audio from YouTube (internally gets converted using ffmpeg) and it gets stored in 'assets/audios/', if possible with 'wav' extension.

**Download audio file**

```
python app/audio_downloader.py

required arguments:
    --url {url_from_youtube}

optional arguments:
    --name {name_output_file_without_extension}
```

### Way 2
Download the video from YouTube and store it in 'assets/videos/'. Then extract the audio of all the videos from the directory 'assets/videos/' and store them in 'assets/audios/' with 'wav' extension.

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

## Create cache files

# Way 1 (recommended)
`bash run_pipeline.sh`

# Way 2
```

```

**Run application**

`bash run_app.sh {optional: speaker_name}`

**Clean the cache files**

`bash clean_cache.sh`