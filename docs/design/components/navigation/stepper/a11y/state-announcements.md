## State announcements

The `Stepper` announces changes through live regions. You do not need to add your own.

| Event                                                  | Announcement                                                                                                                   |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| The step changes                                       | A polite message, "Step X of N".                                                                                               |
| `Next` or `Finish` is refused                          | An assertive message that names the step. It does not quote your error text.                                                   |
| `Finish` is refused and sends the user to another step | The same message, plus how many steps still need attention. The count is left out when `onComplete` returns the step to go to. |
| An async check is pending                              | A polite "Loading" message.                                                                                                    |

The step list does not rely on color or icons alone. A step with the status `invalid` or `valid` also gets the hidden text "(error)" or "(complete)".

- **Do** show your error text next to the field, for example with `FormFieldMessages.Item`. The `Stepper` announces which step needs attention, but it does not read your message.
- **Do** set a `Stepper.ErrorMessage` so the step list explains the error as well.
