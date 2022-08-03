This page covers comparisons of payload, performance, imperceptibility and robustness for all supported algorithms.

## Quick Reference

| Algorithm | Domain | Best-Suited Purpose | Remarks |
| :-------: | :----: | :-----------------: | --- |
| `img`     | DT CWT | Sparse watermarking | Strong robustness per frame with good imperceptibility |
| `seq`     | DT CWT | A/B fragments encoding | Robust per short segment, works for pre-release content |

`img`: This algorithm embeds a text image as watermark with good imperceptibility. Although it's aimed at strong robustness of watermark in each frame, the recommended usage is to watermark every frame of a short segment (at least 1 sec) to guarantee strong enough robustness against transcoding.

`seq`: This algorithm embeds a completely invisible watermark into a video segment (1 ~ 2 sec) based on a key provided by the user. It's designed to detect whether a segment is watermarked by a specific key or not. By watermarking different segments with different keys, A/B fragments encoding can be achieved. It also works for pre-release content by watermarking with a unique key per user.

Read these papers for a deep understanding: [10.1109/TIFS.2008.927421](https://doi.org/10.1109/TIFS.2008.927421), [10.1109/TIFS.2014.2338274](https://doi.org/10.1109/TIFS.2014.2338274)

Potential pitfalls: [10.1109/TSP.2004.833867](https://doi.org/10.1109/TSP.2004.833867)

## Payload

## Performance

### [Standard Sample Video (1080P) 1.92MB](https://github.com/eluv-io/blind-video-watermark/blob/main/examples/videos/bbb-short.mp4)

- Resolution: 1080x1920
- Duration: 4.43s
- Frames: 133

| Algorithm |      CPU:GPU      | Total time |    FPS    | Processes |
|:---------:|:-----------------:|:----------:|:---------:|:---------:|
|   `img`   | Apple M1 Pro Chip |   20.39s   | 6.52 it/s |     8     |
|   `seq`   | Apple M1 Pro Chip |   20.15s   | 6.60 it/s |     8     |

## Imperceptibility

## Robustness