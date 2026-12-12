## Scenarios

Below are common scenarios involving Dynatrace Intelligence that require AI presence to be shown in a consistent way. The Strato components and content patterns to use in each scenario are described below, along with do and don’t content examples.

### AI triggers

AI triggers prompt Dynatrace Intelligence to perform a pre-defined task, such as explain logs or problems, or write a valid DQL query from a natural language prompt. These "conversation starters" open Assist, the Dynatrace AI chat, and run the specified intent. The user can ask follow-up questions or refine the conversation with further details.

#### Strato components

- [Button](https://developer.dynatrace.com/design/components/buttons/Button.md)
- [Menu.Item](https://developer.dynatrace.com/design/components/navigation/Menu.md)
- [AiIcon](https://developer.dynatrace.com/design/icons/functional-icons.md)

#### Content patterns

The content pattern varies slightly depending on where the trigger is located and what appears beside it.

- Triggers in the app interface must have the `AiIcon` in the prefix.
- Triggers in Assist don't have the `AiIcon`.
- Make triggers short but specific. Ideally, 1-3 words.

**If trigger is in app interface**: `AiIcon` + [Imperative verb capitalized] + \[object in lowercase, unless it's a brand name]

![AI trigger in app](https://developer.dynatrace.com/assets/images/ai-presence-conversation-starter-in-app-light-42b7e0149c3287679b9d358b2e49dcde.webp)

| Do                                | Don't                         |
| --------------------------------- | ----------------------------- |
| `AiIcon` Explain problem          | `AiModelIcon` Explain problem |
| `AiIcon` Summarize execution plan | Explaining problem            |
| `AiIcon` Write DQL                | Troubleshoot `AiIcon`         |

**If trigger is in Assist and preceded by an imperative verb, such as "Understand", "Configure", "Analyze"**: \[Object in sentence case]

![AI trigger in chat](https://developer.dynatrace.com/assets/images/ai-presence-conversation-starter-in-chat-light-5fe784756b24abe1b06cb52f9c3fc76c.webp)

| Do                 | Don't                                   |
| ------------------ | --------------------------------------- |
| SLOs               | How to create good SLOs                 |
| Workflows          | workflows                               |
| Maintenance window | Continuous maintenance schedule updates |

**If trigger is in Assist and preceded by "Get started"**: [Imperative verb capitalized] + \[object in lowercase, unless it's a brand name]

| Do                       | Don't           |
| ------------------------ | --------------- |
| Learn DQL basics         | DQL basics      |
| Summarize execution plan | Summarize       |
| Explain problem          | Explain Problem |

### Embedded insights

An embedded insight is a finished AI result shown directly in your app interface, such as a root cause analysis on a problem page or cost insights for a cloud account. Unlike an [AI trigger](#ai-triggers), it doesn't open Assist.

Use an embedded insight when the user needs one answer in place and then continues their work. If the user will likely want to ask follow-up questions or explore in several directions, use an AI trigger instead.

#### Strato components

- [AiIcon](https://developer.dynatrace.com/design/icons/functional-icons.md)
- [AiLoadingIndicator](https://developer.dynatrace.com/design/components/content/AiLoadingIndicator.md)
- [Button](https://developer.dynatrace.com/design/components/buttons/Button.md)
- [Text](https://developer.dynatrace.com/design/components/typography/Text.md)
- [ExternalLink](https://developer.dynatrace.com/design/components/typography/ExternalLink.md)

#### Required elements

![Embedded insight](https://developer.dynatrace.com/assets/images/ai-presence-embedded-insight-light-e0395a99a07eb6e385c6a13c679dbbe1.webp)

Every embedded insight must include:

- **Sparkle icon**: `AiIcon` before the heading, to mark the content as AI-generated.
- **Heading**: Names the outcome, not the technology. See [Heading](#heading).
- **Agent attribution**: Only if a non-default agent produced the result. For example, "by SRE Agent".
- **Loading state**: The [AI loading state](#ai-loading-state), shown where the result will appear so the layout doesn't jump.
- **Streaming**: The response appears as it's generated. Show the footer only after the response is complete.
- **Feedback and copy**: Thumbs up, thumbs down, and copy buttons, the same as on Assist responses.
- **Disclaimer**: The [AI disclaimer](#disclaimer), shown after the response is complete. Never show it on the trigger.
- **Timestamp and refresh**: When the result was generated, such as "Generated 10:06 today", and an icon button to refresh it.
- **Continue in Assist**: A secondary button that opens Assist with the result as context. This is the only way to follow up. Don't add a chat input to your app.

#### When to generate

Generate an embedded insight in one of two ways:

- **Ahead of time**: Generate the insight once, save it, and reuse it. For example, a workflow generates a root cause analysis when a problem opens, so the result is already on the problem page when the user arrives. Never regenerate the insight on every page view.
- **On request**: Generate the insight when the user asks for it, with a trigger button or by opening a dedicated **Insights** tab. Trigger buttons follow the [AI trigger](#ai-triggers) content pattern. For example, `AiIcon` Analyze root cause.

Never generate insights on dashboards, home pages, or app landing pages. Traffic there is high, nothing specific is in view, and the result is usually a summary.

#### Content patterns

##### Heading

Name what the insight is about, in sentence case. Don't name the technology behind it.

| **Do**              | **Don't**              |
| ------------------- | ---------------------- |
| Root cause analysis | AI insights            |
| Cost insights       | Dynatrace Intelligence |
| Session summary     | AI-generated summary   |

##### Empty and error states

If the insight can't be generated, replace it with a short message and, where possible, an action. Never show a raw error.

| Case                                | Message                                                     | Action                                                                                       |
| ----------------------------------- | ----------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| AI isn't enabled in the environment | "Dynatrace Intelligence isn't enabled in this environment." | Link to "Learn how to enable Dynatrace Intelligence". Keep the trigger visible but disabled. |
| The user doesn't have permission    | "You don't have permission to run this analysis."           | "Request access"                                                                             |
| The agent is turned off             | "SRE Agent is turned off for this environment."             | "Open Agent Studio"                                                                          |
| No significant findings             | "No significant findings at this time."                     | None                                                                                         |
| The request failed                  | "We couldn't complete the analysis. Try again."             | "Try again"                                                                                  |

##### Do and don't

| **Do**                                                      | **Don't**                                                                                   |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Generate once and reuse the result, or generate on request. | Regenerate on every page view, or generate on dashboards, home pages, or app landing pages. |
| Lead with the verdict.                                      | Summarize what's already on screen.                                                         |
| Offer "Continue in Assist" for follow-up questions.         | Add a chat input to your app.                                                               |
| Show the disclaimer after the response is complete.         | Show the disclaimer on the trigger.                                                         |
| Show agent attribution for non-default agents.              | Label results from the default agent.                                                       |

### AI feature

Any feature powered by AI, including AI-generated content, must be labeled accordingly.

#### Strato components

- [Chip](https://developer.dynatrace.com/design/components/content/Chip.md) - Make the chip interactive and include a tooltip, such as “AI-powered feature”.
- [AiIcon](https://developer.dynatrace.com/design/icons/functional-icons.md)

#### Content patterns

##### Default

`AiIcon` Intelligence

##### If space is too tight for default

`AiIcon`

![AI feature](./assets/ai-presence-feature-light.webp)

| Do                           | Don't                           |
| ---------------------------- | ------------------------------- |
| `AiIcon` Intelligence        | `AiIcon` Dynatrace Intelligence |
| `AiIcon` (if space is tight) | `AiIcon` AI-generated           |
|                              | by Dynatrace Intelligence       |

### AI loading state

The AI loading animation must appear whenever the AI is working on a response.

#### Strato components

- [AiLoadingIndicator](https://developer.dynatrace.com/design/components/content/AiLoadingIndicator.md)

#### Content patterns

**If there is an object**: [-ing verb capitalized] + [object in lowercase, unless it's a brand name]...

**If there isn't an object**: [-ing verb capitalized]...

- End with an ellipsis (...). **Don't** insert a space before the ellipsis.
- Don't write a whole sentence. Keep to a couple words.

![AI loading](./assets/ai-presence-loading-state-light.webp)

| **Do**            | **Don't**                                   |
| ----------------- | ------------------------------------------- |
| Running DQL...    | Still thinking...                           |
| Analyzing logs... | Reading everything in the knowledge base... |
| Thinking...       | Hold on a minute, I'm thinking...           |
| Analyzing...      | Dynatrace Intelligence is analyzing.        |

### Disclaimer

The AI disclaimer must appear wherever there is a generative AI response or output. It reminds users to verify the facts and logic of AI responses.

The disclaimer is added automatically to outputs in Assist. App creators must add the AI disclaimer if the AI output is in the app interface. Exception: The disclaimer may be omitted in small areas if an [AI feature](#ai-feature) `Chip` is used.

#### Strato components

- [Text](https://developer.dynatrace.com/design/components/typography/Text.md)
- [ExternalLink](https://developer.dynatrace.com/design/components/typography/ExternalLink.md)

#### Content pattern

Use this exact phrase: "Dynatrace Intelligence is an AI system. Verify before acting on important information."

- Use the `ExternalLink` component to link the words "Dynatrace Intelligence" to the Dynatrace Intelligence overview page in Dynatrace Documentation.

![AI disclaimer](https://developer.dynatrace.com/assets/images/ai-presence-disclaimer-light-067a6bac99634b688134148c21c5d700.webp)
