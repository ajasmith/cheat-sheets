# ffmpeg cheat sheet

## Notes
- As far as I can work out, you can't modify files in place, so you need to output to a temporary file and then overwrite the original file afterwords.

## Audio commands
### Suppress output
`ffmpeg {args} -hide_banner -loglevel error`

### Add album art
`ffmpeg -i audio.mp3 -i art.jpg -map 0:a -map 1:v -c copy -id3v2_version 3 []-metadata:s:v title="Album cover" -metadata:s:v comment="Cover" out.mp3`

### Convert to aiff
`ffmpeg -i in.flac -f aiff -acodec pcm_s16le -write_id3v2 1 out.aiff`

### Convert to mp3
`ffmpeg -i in.flac -vn -ac 2 -b:a 320k out.mp3`

### Set title and track number metadata
`ffmpeg -i in.mp3 -c:a copy -metadata title={title} -metadata track={#} out.mp3`


## Video commands
