# Deck Preflight

A Claude skill that checks a card deck JSON file before you use it in a game or a print run.

It is a set of instructions for Claude. It holds no program. Claude reads your deck file and does the checks itself, so the report is marked as not machine-checked.

## What it checks

- **Shape.** The file is valid JSON with a `cards` or `deck` list.
- **Required fields.** Each card has an `id` and a `name`, or the fields you name.
- **Duplicates.** The same ID twice is an error. The same name twice is a warning.
- **Images.** Each image file a card names exists in your image folder.
- **Recommended fields.** How many cards lack a description, an image or a category.

## How to use it

Ask Claude, for example: "run a preflight check on deck.json, images are in ./images".

Claude does not change your deck. It lists the fixes and waits for you.

## Data and privacy

- The skill collects nothing and sends nothing.
- Claude reads the deck file and the image folder you name. It reads file names in that folder, not the images.
- Your Claude conversation is covered by Anthropic's privacy policy: https://www.anthropic.com/legal/privacy

## Library

This repository also holds a small program that runs the same checks without Claude. Its source is in `src/`, with tests in `tests/`.

## Licence

CC0-1.0. See `LICENSE`.
