## Drag and drop

`Surface` doesn't implement dragging. The `dragged` property only applies drag styles. If you make a `Surface` draggable in your app:

- **Do** provide an alternative that moves the surface with a single pointer and no dragging, such as a menu with move actions. This is required by [WCAG 2.5.7](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements).
- **Do** make sure the surface can be moved using only a keyboard. This is required by [WCAG 2.1.1](https://www.w3.org/WAI/WCAG22/Understanding/keyboard).
