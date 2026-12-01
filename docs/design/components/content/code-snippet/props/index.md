Use the `CodeSnippet` to display a code block in a read-only context. By default, the code is formatted but not highlighted.

**`CodeSnippetProps`**

```ts
export declare type CodeSnippetProps = WithChildren & StylingProps & DataTestId & MaskingProps & AriaLabelingProps & BehaviorTrackingProps & CodeSnippetHeightProps & {
    language?: HighlightLanguage;
    allowCopy?: boolean;
    showCopyAction?: boolean;
    showLineNumbers?: boolean;
    lineBreaks?: boolean;
    onCopy?: () => void;
    size?: 'default' | 'condensed';
    onFocus?: (e: FocusEvent<HTMLDivElement>) => void;
    onBlur?: (e: FocusEvent<HTMLDivElement>) => void;
    onFocusChange?: (isFocused: boolean) => void;
};
```
