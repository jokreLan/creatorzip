# How to compress a video to a specific file size

Target-size compression starts with a bitrate budget. The available bytes are shared by the video stream, the audio stream, and container overhead, so there is no single quality setting that can guarantee the same result for every source video.

## Estimate the total bitrate budget

Use this practical approximation:

```text
total bitrate in kbps = target size in MB × 8,000 ÷ duration in seconds
```

Then subtract the audio bitrate and reserve roughly 5% to 10% for MP4 container overhead and encoder variation.

## Example: a two-minute video under 25MB

For a 120-second video with 128 kbps audio:

```text
25 × 8,000 ÷ 120 = 1,667 kbps total
1,667 - 128 = 1,539 kbps before overhead
1,539 × 0.92 ≈ 1,416 kbps video bitrate
```

A starting video bitrate around 1,400 kbps gives the encoder some headroom. High-motion footage may need a lower resolution or a shorter duration to remain watchable at the same target size.

## Why the first export can miss the target

- Encoders do not produce perfectly fixed output sizes.
- Complex motion and visual noise require more bits.
- Audio and MP4 metadata consume part of the budget.
- Browser and codec support vary by device.

A target-size workflow should measure the first result and retry with a smaller bitrate when necessary. It should also make clear that the target is an estimate rather than a mathematical guarantee.

## Reduce duration before reducing quality

Removing an unwanted intro or outro is often the cleanest way to lower file size. A shorter video gives every remaining second a larger share of the bitrate budget, which can preserve more detail than compressing the full duration more aggressively.

CreatorZip combines start/end trimming with local browser compression. You can choose a 10MB or 25MB goal, enter a custom maximum size, and export without uploading the original file when browser processing is supported.

- [Open the CreatorZip video compressor](https://creatorzip.app/)
- [Use the video bitrate calculator](https://creatorzip.app/guides/video-bitrate-calculator)
- [Read the full target-size compression guide](https://creatorzip.app/guides/how-to-compress-a-video-to-a-specific-file-size)
