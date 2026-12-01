## Modes

Assume unattended mode unless the consumer is clearly present in the session.

**Unattended.** Apply the codemod results and the required migrations. Skip every section whose first line starts with `> **Opt-in feature:**`. Do not make decisions for the consumer.

**Attended.** Finish the codemod results and the required migrations first. Then handle each opt-in section in turn:

1. Run the section's **Detect** step over the consumer's repository.
2. If nothing matches, mention the section in one line and move on.
3. If there are matches, show the section title and the match count. List each match with `file:line` and the proposed diff from the **Propose** step, then ask the question from the **Ask** step.
4. Do not edit anything before the consumer answers. Apply only the changes they accept.

End with a summary that lists the sections applied, declined, uncertain and without matches. Do not write declined sections to the repository.

---

Each section below corresponds to a change in this release that requires consumer attention. Sections are separated by `---`.
