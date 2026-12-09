# Lyrixia

**Lyrixia** is a Python-based tool designed to convert lyric JSON files from *word-level* and *lyric-blocks* formats into a simpler JSON structure, ready to be used by a lyric renderer.

## Usage

### Convert

This program uses converted lyrics.json files that you can get by uploading a song into a website
called [Lyrics Timestamps](https://lyrictimestamps.com/)

You can upload a .mp3 files and get the lyrics from the internet to which the site can guess the lyrics timing before you can further adjust the timings, for better results please **do not use wireless or bluetooth headphones** whilst adjusting the timings

Once you've went through all of the adjusting process, you will be given some options to download the lyrics timing in the form of .json files

Choose the two that ends with ***_blocks.json** and ***_wordlevel.json**, download them and use the lyrics_json_converter.py script to convert them to the .json file format that is used in the program by:

Running the following command in your terminal:

```bash
python lyric_json_converter.py "file_blocks.json" "file_wordlevel.json" -o "hasil.json"
```
### Running

Create venv and enter venv

Install the 'requirements.txt' using ```pip3 install -r requirements.txt```


