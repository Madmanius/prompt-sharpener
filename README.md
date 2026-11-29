# Prompt Sharpener

A Claude skill that rewrites a rough request into a sharper prompt, shows it with its assumptions, and waits for your "go" before doing any work.

## What it does

- `sharpen <request>` or `/sharpen <request>`: sharpens one request
- `sharpen on` / `sharpen off`: sharpens every substantive request in the chat, or stops
- Pulls context from the current chat, memory and past chats
- Lists up to 5 assumptions so you can fix wrong guesses before the work starts
- Keeps secrets and personal data out of the prompt (uses placeholders)

## Install

1. Download `prompt-sharpener.zip` from the [Releases](../../releases) page, or zip the `prompt-sharpener` folder yourself.
2. In Claude, open the skills section of Settings and upload the zip.
3. Start a chat and type: `sharpen write a linkedin post about our new feature`

## Example

**You:** `sharpen write a linkedin post about our new feature`

**Claude:** shows a sharpened prompt (audience, goal, format, tone, checks), lists its assumptions, and asks you to reply "go".

## License

MIT. See [LICENSE](LICENSE).
