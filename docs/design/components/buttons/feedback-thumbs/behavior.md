## Behavior

- The selection changes only when the Hub confirms the recorded thumb. If the user closes the form with the close button or Escape, or if the Hub cannot record the rating, the selection stays as it was and `onChange` is not called.
- A click on the selected thumb sends nothing. A click on the other thumb records a new rating. Users cannot clear a rating.
- While the Hub handles a click, both buttons ignore clicks, so one click sends one rating.
- Each instance keeps its own state, so several instances can be on the same page.
- If the Hub cannot record the rating directly, for example without the RUM agent, it shows the comment form instead.

> **Note**
>
> The Hub records the rating. Users need the right to run the Hub app (`app-engine:apps:run`). An admin can limit this right to some apps. Then no rating is recorded, and the selection does not change.
