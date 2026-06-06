# CodeNoNo

CodeNoNo is a custom animated pet for Codex Desktop: a compact floating AI coding companion with a rounded white body, glossy screen face, cyan eyes, rabbit-ear energy antennae, and a calm sci-fi assistant personality.

It is designed as a lightweight desktop coding companion that reacts to Codex workflow states such as idle, running, waiting, review, and failure.

## Preview

The generated pet atlas and QA previews are included under `run-codenono/`.

- Contact sheet: `run-codenono/qa/contact-sheet.png`
- Action gallery: `run-codenono/qa/action-gallery.html`
- Final spritesheet: `run-codenono/final/spritesheet.webp`

Open `run-codenono/qa/action-gallery.html` in a browser to preview all animations at once.

## Character

CodeNoNo is a small floating assistant robot built for a developer workflow:

- white rounded capsule body
- black glossy screen face
- cyan glowing symbolic eyes
- blue-and-white rabbit-ear energy antennae
- small side light-wings
- subtle futuristic body lines
- soft, protective, slightly playful coding-pet behavior

The design is original, while keeping the broad feeling of a friendly sci-fi helper pet.

## Animation States

The spritesheet follows the Codex pet atlas layout with 9 animation rows:

| Row | State | Meaning |
| --- | --- | --- |
| 0 | `idle` | Calm floating default state |
| 1 | `running-right` | Moving or being dragged to the right |
| 2 | `running-left` | Moving or being dragged to the left |
| 3 | `waving` | Friendly greeting |
| 4 | `jumping` | Small happy jump |
| 5 | `failed` | Failure or error feedback |
| 6 | `waiting` | Waiting for user input |
| 7 | `running` | Codex is working or thinking |
| 8 | `review` | Reviewing, checking, or inspecting |

The final atlas is `1536 x 1872`, using `192 x 208` cells.

## Installation

Copy the final pet files into your Codex custom pet/avatar directory.

For current Codex Desktop builds that read custom avatars:

```text
%USERPROFILE%\.codex\avatars\codenono\
  avatar.json
  spritesheet.webp
```

For older pet-based builds:

```text
%USERPROFILE%\.codex\pets\codenono\
  pet.json
  spritesheet.webp
```

Example manifest:

```json
{
  "id": "codenono",
  "displayName": "CodeNoNo",
  "description": "A compact floating AI coding companion robot with a white rounded body, black glossy screen face, cyan glowing eyes, rabbit-ear energy antennae, small blue light wings, and calm protective coding-pet behavior.",
  "spritesheetPath": "spritesheet.webp"
}
```

After copying the files, restart Codex Desktop or refresh the pet/avatar list in Settings.

## WSL Note

Some Codex Desktop builds on Windows with WSL app-server mode may not discover custom pets because the app constructs a mixed Windows/POSIX path.

If the custom pet does not appear even though the files are in the correct directory, a local patched Codex copy may be required. This repository keeps the downloaded patch inspection files under `patch-inspect/`, but the original Codex installation should not be modified directly.

## Repository Layout

```text
.
+-- README.md
+-- run-codenono/
|   +-- final/
|   |   +-- spritesheet.webp
|   |   +-- spritesheet.png
|   |   +-- validation.json
|   +-- qa/
|       +-- action-gallery.html
|       +-- contact-sheet.png
|       +-- previews/
|       |   +-- idle.gif
|       |   +-- running-right.gif
|       |   +-- running-left.gif
|       |   +-- waving.gif
|       |   +-- jumping.gif
|       |   +-- failed.gif
|       |   +-- waiting.gif
|       |   +-- running.gif
|       |   +-- review.gif
|       +-- run-summary.json
+-- patch-inspect/
```

## Validation

The generated atlas has been validated by the hatch-pet pipeline:

- final WebP atlas exists
- atlas size is `1536 x 1872`
- frame cells follow the `192 x 208` layout
- unused cells are transparent
- preview GIFs are generated for all 9 rows

## License

Add your preferred license before publishing. If you do not have a specific requirement, MIT is a simple default for sharing the pet files and documentation.
