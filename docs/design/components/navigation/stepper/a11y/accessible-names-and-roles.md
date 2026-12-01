## Accessible names and roles

The `Stepper` marks the current step with `aria-current="step"`. A disabled step is marked `aria-disabled`. It stays reachable with the arrow keys, so screen reader users can find it and hear that it is unavailable.

- **Do** give every step a short, distinct `Stepper.Title`. It names the step in the list and in its panel.
- **Do** add `aria-label`, `aria-labelledby`, or `aria-describedby` on `Stepper.Step` only when the title is not descriptive enough.
