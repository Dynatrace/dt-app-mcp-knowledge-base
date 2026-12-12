The `Video` shows a single video that fills its container, and can open it in a lightbox. With a poster, it downloads the video only when the user asks for it.

**`VideoProps`**

```ts
export declare type VideoProps = Omit<VideoBaseProps, 'lightbox'> & VideoLightboxProps;
```
