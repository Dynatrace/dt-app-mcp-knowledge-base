## StepperPanel

`StepperPanel` holds the content of one step. An inactive panel stays mounted but hidden, so the fields of other steps keep their values and their validation.

**`StepperPanelProps`**

| Prop          | Type        | Default | Description                                                                                                                  |
| ------------- | ----------- | ------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `isActive`    | `boolean`   | `false` | Whether this panel is the currently active step. A panel that is not active stays mounted but is hidden and not interactive. |
| `title`       | `ReactNode` |         | Step title, rendered in the panel heading. It also names the panel for assistive technology.                                 |
| `description` | `ReactNode` |         | Optional description rendered below the title.                                                                               |
| `children`    | `ReactNode` |         | Main panel body content.                                                                                                     |
