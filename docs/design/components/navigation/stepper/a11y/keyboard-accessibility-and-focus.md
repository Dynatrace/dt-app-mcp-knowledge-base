## Keyboard accessibility and focus

The step list has one tab stop: the current step. Use the arrow keys to move focus between steps, and press Tab to leave the list.

| Key          | Behavior                                                   |
| ------------ | ---------------------------------------------------------- |
| Up, Left     | Moves focus to the previous step.                          |
| Down, Right  | Moves focus to the next step.                              |
| Enter, Space | Selects the focused step. Does nothing on a disabled step. |

After a step change, the `Stepper` moves focus to the first focusable element in the new step's content. If the content has none, focus goes to the first button in the footer.

When `Next` or `Finish` is refused, focus stays on the button that was pressed. If `Finish` sends the user to another step, focus moves into that step's content instead.

- **Don't** move focus yourself after a step change. The `Stepper` already moves it into the new step.
