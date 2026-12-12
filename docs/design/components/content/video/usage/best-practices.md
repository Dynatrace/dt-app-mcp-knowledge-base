## Best practices

- Provide a `poster`, so only the poster loads until the user asks for the video. Use a poster with the same aspect ratio as the video, because the video jumps to its own size when it loads.
- Set `width` and `height` to the size of the video, so the layout doesn't shift while the poster or video loads. They set the aspect ratio, and the video still fills its container.
- Provide a track with `kind="captions"` using `Video.Track` for every video with sound.
- If the video shows information that the audio doesn't describe, provide an audio description or a text alternative next to the video.
- Give the video a name with `aria-label`, or with the `title` of the `lightbox`.
- Use `autoPlay` only for short, silent clips. A video with `autoPlay` is muted by default and shows controls, so users can pause it.
- If you turn off `controls`, provide another way to pause the video.
- Use a `lightbox` when the video is too small to watch inline, for example in a `Microguide`.
