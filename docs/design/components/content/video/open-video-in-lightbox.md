## Open video in lightbox

Pass an object with a `title` to `lightbox` and provide a `poster`, and `Video` shows the poster with a play button instead of the video. A click on the poster opens the video in a modal and starts it right away. Set `autoPlay` to `false` so users start it in the modal themselves. The video loads only when the modal opens, and closing the modal stops it. The `title` names the modal and is part of the label of the play button, so users can tell several videos apart.

**Lightbox**

```tsx
import { Video } from '@dynatrace/strato-components/content';

const Lightbox = () => {
  return (
    <Video
      src="https://app-cdn.dynatrace.com/videos/placeholder-loop-9GZjpCxo.mp4"
      poster="https://app-cdn.dynatrace.com/images/placeholder-loop-poster-mxXTcfyW.png"
      width={320}
      height={180}
      style={{ width: 320 }}
      // highlight-next-line
      lightbox={{ title: 'Example teaser' }}
    />
  );
};
```

`Video` always renders a wrapper element. `id`, `className`, `style`, `data-testid`, the `ref`, the masking attributes and the behavior tracking attributes apply to the wrapper, with and without a lightbox and also when the error state shows. With a lightbox, the masking attributes also apply to the modal, so the video stays masked while it plays. All other props apply to the `<video>`. With a lightbox, the `<video>` is in the modal. The `ref` points to the wrapper, never to the `<video>`.
