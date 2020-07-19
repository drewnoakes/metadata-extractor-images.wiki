In general, we are only interested in the metadata attached to media files. The metadata tends to be a very small percentage of the content within the file. Where possible we aim to reduce the media content without modifying metadata.

## QuickTime / MOV files

It's possible to reduce the length of `.mov` files using `ffmpeg`:

```
ffmpeg -ss 00:00:00.0 -i large.mov -c copy -t 00:00:00.5 small.mov -movflags use_metadata_tags
```

This cuts the video in `large.mov` so only the first 500ms is retained, and written to `small.mov`.