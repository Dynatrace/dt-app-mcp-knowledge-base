### Updates

#### Forms

- Text labels in input buttons, such as `TextInput.Button`, now have the same padding as a regular `Button`. (APPDEV-21126)
- Buttons inside read-only input fields, such as the show/hide button of `PasswordInput`, no longer look disabled and keep their regular styling, so users can tell they are still interactive. (APPDEV-21126)
- You can now show the validation errors of a form control as soon as it mounts with the new `validationMode` prop, for example when a form loads a saved value that is already invalid. (APPDEV-19307)
