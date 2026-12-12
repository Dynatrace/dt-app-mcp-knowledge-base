## Add a video

To show a video, use the [`Video`](https://developer.dynatrace.com/design/components/content/Video.md) component in the `Visual` slot. A `lightbox` opens the video in a modal above the `FeatureHighlight`, so users can watch it at full size.

**VisualVideo**

```tsx
import { useState } from 'react';

import { Button } from '@dynatrace/strato-components/buttons';
import { FeatureHighlight, Video } from '@dynatrace/strato-components/content';
import { OptionsIcon } from '@dynatrace/strato-icons';

const VisualVideo = () => {
  const [open, setOpen] = useState(true);
  const [buttonRef, setButtonRef] = useState<HTMLButtonElement | null>(null);

  return (
    <>
      <Button
        variant="emphasized"
        onClick={() => setOpen(!open)}
        ref={setButtonRef}
      >
        <Button.Prefix>
          <OptionsIcon />
        </Button.Prefix>
        See Options
      </Button>

      <FeatureHighlight
        open={open}
        onClose={() => setOpen(false)}
        anchor={buttonRef}
      >
        <FeatureHighlight.Title>
          Complex data can be visualized in different ways.
        </FeatureHighlight.Title>
        {/* highlight-start */}
        <FeatureHighlight.Visual>
          <Video
            src="https://app-cdn.dynatrace.com/videos/placeholder-loop-9GZjpCxo.mp4"
            poster="https://app-cdn.dynatrace.com/images/placeholder-loop-poster-mxXTcfyW.png"
            lightbox={{ title: 'Example teaser' }}
          />
        </FeatureHighlight.Visual>
        {/* highlight-end */}
      </FeatureHighlight>
    </>
  );
};
```
