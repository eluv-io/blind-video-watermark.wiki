This page shows examples and documentations for the command line interface of `blind-video-watermark`.

## Embed a text image 

The following command watermarks a video by a text image with key 123 in parallel with 8 processes.

```shell
bvw embed -a img -wm wm.jpg -i input.mp4 -o output.mp4 -k 123 -j 8
```

Detailed explanation of the arguments:

```shell
bvw embed -a img \                # use `img` embedding algorithm
    -wm wm.jpg \                  # set watermark image (alpha channel not supported)
    -i input.mp4 -o output.mp4 \  # set input and output video path
    -k 123 \                      # set 123 as key
    -str 1.0 \                    # set watermarking strength (the default is 1.0)
    -j 8 \                        # run in parallel with 8 processes
```