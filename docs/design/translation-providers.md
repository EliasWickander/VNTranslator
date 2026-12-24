# Translation providers

Builds on: [Controls and settings](overview.md#controls-and-settings), [Privacy and control](overview.md#privacy-and-control) and [Translation rules](overview.md#translation-rules).

## Summary

The player chooses one translation provider and model for all games. Cloud translation uses the player's own credentials. Local translation is a later option with the same reading and translation rules.

## Goals

Let the player connect a provider, understand what leaves the PC and read without having to tune the translation model for each game.

## Player Experience

You follow the setup instructions for your cloud provider, enter your own key and test the connection using the recommended model. You start a second game without entering the key again or creating a VNTranslator account.

## Rules

### Choosing a provider

- Keep provider and model selection in global settings. Offer a recommended model and a connection test that reports whether the configuration works.
- Use the selected provider and model for new requests in every game. Keep [matching cached translations](translation-cache.md#changing-providers-or-models), layouts and game glossaries. Do not ask players to set prompts, sampling parameters or the length of conversation context.
- Protect saved keys with Windows credential storage. Translation requests go directly to the configured provider with only the text and relevant context described in the overview.
- A local model translates on the player's PC. The player does not need to manage a separate server during play. Choosing local translation does not authorize sending the same text to a cloud provider.

### Monthly spending limit

- Show estimated costs based on actual usage for each game. The player can set one monthly spending limit across all cloud translation requests in VNTranslator. It is off by default.
- Count spending across games, sessions, models and cloud providers. Switching between them does not start a new allowance.
- Explain that VNTranslator uses an estimate. The provider's bill can differ; this is not a guaranteed billing cap.

### Edge Cases

- When estimated monthly spending reaches or exceeds the limit, suspend new paid requests, including retries and requests to regenerate past entries. Explain why the request cannot proceed and leave the original text accessible.
- Matching cached translations and local translation remain available at the limit. Never substitute an unrelated cached result for an entry that needs a new translation.
- For a rejected key, direct the player to the credential settings. For a connection failure or unavailable provider, offer a retry. Keep the original Japanese accessible without a modal interruption during play.
- If a provider refuses a passage, tell the player that translation failed. The player can choose another configured provider. Do not silently change the meaning or send the passage to a different service.
