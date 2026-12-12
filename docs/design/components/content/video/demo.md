## Demo

`Video` shows a single video that fills its container. All native `<video>` attributes pass through. Set `width` and `height` to the dimensions of the video, so the layout doesn't shift while the poster or video loads. They set only the aspect ratio, not the displayed size. Use a `poster` with the same size as the video. Until the video loads, the poster sets its size, so a poster with another size makes the video jump when it loads.

**Basic**

```tsx
import { Video } from '@dynatrace/strato-components/content';

const Basic = () => {
  return (
    <Video
      src="https://app-cdn.dynatrace.com/videos/placeholder-loop-9GZjpCxo.mp4"
      poster="https://app-cdn.dynatrace.com/images/placeholder-loop-poster-mxXTcfyW.png"
      width={640}
      height={360}
      style={{ width: 640 }}
      // highlight-next-line
      aria-label="Example teaser"
    />
  );
};
```
