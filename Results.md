This page covers comparisons of payload, performance, imperceptibility and robustness for all supported algorithms.

## Quick Reference

| Algorithm | Domain | Best-Suited Purpose | Remarks |
| :-------: | :----: | :-----------------: | --- |
| `img`     | DT CWT | Sparse watermarking | Strong robustness per frame with good imperceptibility |
| `seq`     | DT CWT | A/B fragments encoding | Robust per short segment, works for pre-release content |

`img`: This algorithm embeds a text image as watermark with good imperceptibility. Although it's aimed at strong robustness of watermark in each frame, the recommended usage is to watermark every frame of a short segment (at least 1 sec) to guarantee strong enough robustness against transcoding.

`seq`: This algorithm embeds a completely invisible watermark into a video segment (1 ~ 2 sec) based on a key provided by the user. It's designed to detect whether a segment is watermarked by a specific key or not. By watermarking different segments with different keys, A/B fragments encoding can be achieved. It also works for pre-release content by watermarking with a unique key per user, though the extraction time scales with the number of users in this case.

Read these papers for a deep understanding: [10.1109/TIFS.2008.927421](https://doi.org/10.1109/TIFS.2008.927421), [10.1109/TIFS.2014.2338274](https://doi.org/10.1109/TIFS.2014.2338274)

Potential pitfalls: [10.1109/TSP.2004.833867](https://doi.org/10.1109/TSP.2004.833867)

## Payload

`img`: the watermark is a text image of size approximately $\frac{h}{8}:\frac{w}{8}$ if the input frame size is $h:w$. Refer to the sample [watermark](https://github.com/eluv-io/blind-video-watermark/blob/main/examples/wms/wm.jpg).

`seq`: The key must be between $0$ and $2^{32} - 1$. The exact payload depends on use cases (A/B fragments encoding or others).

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

| Algorithm | Imperceptibility |  PSNR  |   SSIM  |
|:---------:|:----------------:|:------:|:-------:|
|   `img`   |       Good       | 49.508 | 0.98407 |
|   `seq`   |       Best       | 49.672 | 0.98565 |

Note: PSNR and SSIM can't represent the imperceptibility of watermarks for human eyes.

## Robustness

|                       | `img` | `seq` |                                                                                               Remarks                                                                                              |
|:---------------------:|:-----:|:-----:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|      Compression      |  Yes  |  Yes  |                                                                                                                                                                                                    |
|        Resizing       |  Yes  |  Yes  |                                                                                   Original frame size is required                                                                                  |
|        Cropping       |  Yes  |  Yes  |                                          Certain preprocessing is required for cropped video for `img` <br>Use `slow` mode to extract watermark for `seq`                                          |
|        Rotation       |  Yes  |  Yes  | It's necessary to rotate video back if the angle of rotation is too large.<br>Refer to [10.1109/TIFS.2014.2338274](https://doi.org/10.1109/TIFS.2014.2338274) for recovery in case of small angles |
| Frame rate conversion |  Yes  |  Yes  |                                   Frame-by-frame approaches are naturally robust against frame rate change<br>(unless you have a synchronization issue with keys)                                  |
|     Screencasting     |  Yes  |  Yes  |                                                                                                                                                                                                    |
|       Camcording      |  Yes? |  Yes? |                                                                     Theoretically yes but needs to be confirmed by experiments                                                                     |