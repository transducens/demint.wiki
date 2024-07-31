# Preparing data
Go to the root directory `demint`.

## Download audio from YouTube (optional)

### Way 1
Download directly the audio from YouTube (internally gets converted using ffmpeg) and it gets stored in 'assets/audios/', if possible with 'wav' extension.

**Download audio file**

```bash
python app/audio_downloader.py

required arguments:
    --url {url_from_youtube}

optional arguments:
    --name {name_output_file_without_extension}
```

### Way 2
Download the video from YouTube and store it in 'assets/videos/'. Then extract the audio of all the videos from the directory 'assets/videos/' and store them in 'assets/audios/' with 'wav' extension.

**Download video file**
```bash
python app/video_downloader.py

required arguments:
    --url {url_from_youtube}

optional arguments:
    --name {name_output_file_without_extension}
```

**Extract audio**
```bash
python app/extract_audio.py
```

## Create cache files

### Way 1 (recommended)
```bash
bash run_pipeline.sh
```

### Way 2
```bash
# Extract the audios
# From assets/videos/ to assets/audios/
python app/extract_audio.py

# Diarize the audios
# From assets/audios/ to cache/diarized_audios/
python app/diarize_audio.py

# Transcribe the audios
# From cache/diarized_audios/ to cache/diarized_transcripts/
python app/whisper.py

# Extract the sentences of the transcript
# From cache/diarized_transcripts/ to cache/raw_sorted_sentence_collection/
python -m app.prepare_sentences

# Extract the errors from the sentences
# From cache/raw_sorted_sentence_collection/ to cache/errant_all_evaluation/
python -m app.obtain_errors

# Explain the errors for each sentence
# From cache/errant_all_evaluation/ to cache/explained_sentences/
python -m app.explain_sentences

# Get RAG (Retrieval-Augmented Generation )data for each sentence
# From cache/explained_sentences/ to cache/rag_sentences/
python -m app/rag_sentences
```

**Run application**
```bash
python user_app.py [-h] --conver CONVER [--speaker SPEAKER] [--port PORT] [--log LOG]

required arguments:
    --conver {name_of_the_conversation}

optional arguments:
    -h, --help # Prints the help message
    --speaker {speaker_name} # Sets what speaker you want to execute the conversation with
    --port {server_port} # Sets the port for communication with the server
    --log {1 or 0} # Sets if the conversation will be logged, 1 for True and 0 for False
```

**Clean the cache files**

```bash 
bash clean_cache.sh
```