## Customize error state

When the video cannot be loaded or played, `Video` shows a localized default message. Use `Video.ErrorState` to replace it with your own content. `onError` fires in both cases. The error state keeps the size of the video, so the layout doesn't shift. With a lightbox, the error state shows in the modal, and the modal keeps its size. After the modal closes, the error state replaces the poster and the play button, and keeps the size of the poster.

**ErrorState**

```tsx
import { Video } from '@dynatrace/strato-components/content';

const ErrorState = () => {
  return (
    <Video
      src="https://example.com/this-video-does-not-exist.mp4"
      width={640}
      height={360}
      style={{ width: 640 }}
      aria-label="Unavailable video"
    >
      {/* highlight-start */}
      <Video.ErrorState>Video unavailable</Video.ErrorState>
      {/* highlight-end */}
    </Video>
  );
};
```
