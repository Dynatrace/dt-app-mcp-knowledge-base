## Browser limitation

The `MapView` component uses WebGL for rendering. Browsers impose implementation-dependent limits on simultaneous WebGL contexts. Opening many maps or browser tabs can exceed the available limit, causing the browser to revoke a context. This is known as a WebGL context loss.

When a context loss occurs, the `MapView` automatically detects it and replaces the map with a built-in fallback state that informs the user and offers a **Refresh** button to re-attempt rendering. The same fallback state is shown when the map keeps failing to render. Unlike the loading and error states, this fallback is not customizable, except that a custom `<ErrorState />` replaces it after repeated rendering errors. To react to the loss, for example for analytics, use the `onContextLostError` prop.

Select **Simulate WebGL context loss** in the example below to see how the component behaves when the context is lost:

**WebGLContextLoss**

```tsx
import { useRef } from 'react';

import { Button } from '@dynatrace/strato-components/buttons';
import { DotLayer, MapView, MapViewRef } from '@dynatrace/strato-geo';

const cities = [
  { id: 'vienna', longitude: 16.3738, latitude: 48.2082 },
  { id: 'linz', longitude: 14.2858, latitude: 48.3069 },
  { id: 'madrid', longitude: -3.7038, latitude: 40.4168 },
  { id: 'london', longitude: -0.1276, latitude: 51.5072 },
  { id: 'cairo', longitude: 31.2357, latitude: 30.0444 },
];

const WebGLContextLoss = () => {
  const mapRef = useRef<MapViewRef>(null);

  const handleSimulateContextLoss = () => {
    const canvas = mapRef.current?.element?.querySelector('canvas');
    const context = canvas?.getContext('webgl2') ?? canvas?.getContext('webgl');
    context?.getExtension('WEBGL_lose_context')?.loseContext();
  };

  return (
    <>
      <Button onClick={handleSimulateContextLoss}>
        Simulate WebGL context loss
      </Button>

      <MapView ref={mapRef} height={400}>
        <DotLayer data={cities} />
      </MapView>
    </>
  );
};
```
