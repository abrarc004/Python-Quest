# Python Quest — A World Saved by Code

**v0.8.2 · Public beta candidate**

> Don't just learn to code. Code to play.

Python Quest is a story-driven, browser-based RPG that introduces programming through adventure. Explore Pytheria, help its inhabitants and restore a world that has forgotten its instructions. Build programs to unlock gates, solve puzzles and change the world around you.

The project's aim is to spark curiosity about coding, especially among young beginners, and help them progress from playing to creating.

## Play

Open `index.html` in a modern browser, or visit the GitHub Pages URL displayed in this repository's **Settings → Pages** after deployment.

- Start in **Learn** mode to observe a demonstration.
- Use **Practice** to build on starter blocks.
- Try **Challenge** to solve quests independently.
- Use the D-pad, keyboard or map taps to explore.
- Build blocks and press **RUN CODE** to cast your program.
- Switch to **VIEW PYTHON** to see the corresponding code representation.

The default editor uses Blockly when the external library loads. The built-in Tap editor is available as an alternative, including when Blockly is unavailable.

## What's included

- An interactive forest overworld with characters, dialogue and unlockable areas.
- 12 learning quests and one final guardian assessment.
- Sequence, output, arithmetic, variables, input, conditions, if/else, logic, loops, counters and problem-solving.
- Three learning modes, XP and mastery tracking.
- A Python-style code preview.
- Browser-local quest progress (no account or server required).

## Important beta notes

- This is a learning RPG simulator, not a full Python interpreter. Game actions such as `move_forward()` are simulated; the Python preview is read-only.
- The project was previously tested for all 13 quests using an offline logic test harness. Real Android devices and real online Blockly interactions still need broader hands-on testing. Browser behaviour may vary.
- Progress and editor state are stored in the current browser using localStorage. A different device, site URL or cleared browser data may not retain progress. There is no cloud sync.
- Blockly 11.2.2 loads from an external CDN. If the library is blocked or unavailable, use the Tap editor.
- Feedback is welcome. When filing a repository issue or contacting the project creator, describe your browser, device, quest and what happened. Do not include children's names, personal details or sensitive information.

## Deploy

No build step, backend, dependencies to install, or package manager is required.

1. Upload the contents of this package into the root of a GitHub repository (including `index.html`).
2. In repository **Settings → Pages**, choose **Deploy from a branch**.
3. Choose `main` and `/ (root)`, then save.
4. Wait for the Pages deployment and open the URL shown in Settings.

See [DEPLOY.md](DEPLOY.md) for a Malay step-by-step walkthrough and [CHANGELOG.md](CHANGELOG.md) for version history.

## Project rights

Copyright © 2026 Python Quest project creator (Abrar). Original project content is reserved; this beta is provided for ordinary educational play and evaluation. This repository is not offered under an open-source license. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Third-party components remain governed by their own licenses.
