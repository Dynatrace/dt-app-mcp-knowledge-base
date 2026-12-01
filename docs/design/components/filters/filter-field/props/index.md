`FilterField` is an advanced, text-based filtering component. It supports complex data filtering with intuitive filter field syntax and auto-suggestions.

**`FilterFieldProps`**

```ts
export declare type FilterFieldProps = PropsWithChildren<StylingProps & DataTestId & MaskingProps & BehaviorTrackingProps & FormControlProps<string | null, (value: string, tree: FilterFieldTree, isValid: boolean) => void, HTMLDivElement> & {
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
    _flashExternalChanges?: boolean;
    placeholder?: string;
    autoSuggestions?: boolean;
    defaultSuggestionsCount?: {
        empty?: number;
        filled?: number;
    } | number;
    onSuggest?: FilterFieldSuggestionsCallback;
    onFilter?: (filterState: {
        value: string;
        syntaxTree: FilterFieldTree;
        isValid: boolean;
    }) => void;
    customTypes?: FilterFieldCustomTypes;
    validatorMap?: FilterFieldValidatorMap;
    parserConfig?: {
        searchConversion?: boolean;
        jsonPathConversion?: boolean;
        ipAddressConversion?: boolean;
        uidConversion?: boolean;
        timestampConversion?: boolean;
        smartscapeIdConversion?: boolean;
        matchesWildcardConversion?: boolean;
    };
    filterNamespace?: string | null;
}>;
```
