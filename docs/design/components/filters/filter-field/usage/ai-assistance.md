## AI assistance

Turn on AI assistance with the `aiAssist` prop when your users know what they look for but not the keys and values of your data. See [Create filters with AI](https://developer.dynatrace.com/design/components/filters/FilterField.md#create-filters-with-ai) for setup and behavior.

Don't use AI assistance as a replacement for good key and value suggestions. Users who know the syntax filter faster by typing.

### Conversation starters

- Provide two to four starters. Choose the filters your users create most often.
- Write them the way users talk about their data, for example "errors from the checkout service" instead of `status = ERROR AND container.name = *checkout*`.
- Cover different kinds of requests, such as a term that maps to a key, a condition on a number, and a negation. Starters teach users what to ask.
- Keep each starter to one line.

### Supplementary context

- Describe your domain vocabulary. Name the terms your users say and the statement each one stands for, for example that "errors" means `status = ERROR`.
- Add what the `validatorMap` cannot express, such as which key holds the message text, the default scope of a request, or what a value means.
- Keep it short and factual. Don't repeat the keys and values of the `validatorMap`, because the FilterField already sends them.
