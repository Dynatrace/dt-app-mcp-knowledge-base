## Interactive elements and ARIA

`Surface` renders as a non-interactive `div` by default and can contain interactive elements such as buttons and links.

- **Do** [polymorph the surface](https://public-developer.central.internal.dynatrace.com/design/components/layouts/Surface.md#make-interactive) into a button or link when the whole surface should be clickable.
- **Don't** place other interactive elements inside an interactive `Surface`. Nested interactive elements can fail [WCAG 4.1.2](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value), as described in the axe [nested-interactive rule](https://dequeuniversity.com/rules/axe/4.6/nested-interactive).
