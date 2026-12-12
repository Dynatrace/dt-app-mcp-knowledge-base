## Add captions

Use `Video.Track` to add captions. A prerecorded video with sound needs a track with `kind="captions"`. Users switch tracks on and off through the native controls. Without controls, only the `default` track shows.

**Captions**

```tsx
import { Video } from '@dynatrace/strato-components/content';

const CAPTIONS = `data:text/vtt,${encodeURIComponent(
  'WEBVTT\n\n00:00.000 --> 00:04.000\nThis is an example caption.\n',
)}`;

const Captions = () => {
  return (
    <Video
      src="https://app-cdn.dynatrace.com/videos/placeholder-loop-9GZjpCxo.mp4"
      poster="https://app-cdn.dynatrace.com/images/placeholder-loop-poster-mxXTcfyW.png"
      width={640}
      height={360}
      style={{ width: 640 }}
      aria-label="Example teaser"
    >
      {/* highlight-start */}
      <Video.Track
        kind="captions"
        src={CAPTIONS}
        label="English"
        srcLang="en"
        default
      />
      {/* highlight-end */}
    </Video>
  );
};
```
