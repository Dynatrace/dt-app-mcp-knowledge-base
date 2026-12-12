## Add a video

To show a video, use the [`Video`](https://developer.dynatrace.com/design/components/content/Video.md) component in the `Visual` slot. A `lightbox` opens the video in a modal above the `Microguide`, so users can watch it at full size.

**VisualVideo**

```tsx
import { useState } from 'react';

import { Button } from '@dynatrace/strato-components/buttons';
import { Microguide, Video } from '@dynatrace/strato-components/content';

const VisualVideo = () => {
  const [open, setOpen] = useState(false);

  return (
    <>
      <Button onClick={() => setOpen(true)}>Open Guide</Button>

      <Microguide open={open} onClose={() => setOpen(false)}>
        <Microguide.Step>
          <Microguide.Title>
            Complex data can be visualized in different ways.
          </Microguide.Title>
          {/* highlight-start */}
          <Microguide.Visual>
            <Video
              src="https://app-cdn.dynatrace.com/videos/placeholder-loop-9GZjpCxo.mp4"
              poster="https://app-cdn.dynatrace.com/images/placeholder-loop-poster-mxXTcfyW.png"
              lightbox={{ title: 'Example teaser' }}
            />
          </Microguide.Visual>
          {/* highlight-end */}
        </Microguide.Step>
      </Microguide>
    </>
  );
};
```
