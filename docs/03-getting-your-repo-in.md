# Getting your repo in

## Is it in?

Search for it at the top of the menu, or look on [Components](components.html) under your
GitHub name. A repo is in the atlas when it is

- **in the [OpenVoiceOS](https://github.com/OpenVoiceOS) or [emkay-voice](https://github.com/emkay-voice)
  organisation** and not archived, or
- **listed by [OVOS Klondike Mercantile](https://andlo.github.io/ovos-klondike-mercantile/)**,
  the GitHub-wide directory of OVOS skills and plugins, and not archived.

## Getting on Klondike

Klondike finds repos on its own, every night, in two ways:

1. **A `skill.json` with `pip_spec`** in the repo – the manifest OVOS skills have.
2. **The topic `ovos` or `openvoiceos`** on the repo (on GitHub: the ⚙ next to *About*).

The topic is the easy way for anything that isn't a skill: a plugin, a GUI, a library, a
tool. Klondike's page [for maintainers](https://andlo.github.io/ovos-klondike-mercantile/for-maintainers.html)
has the whole checklist, and how it decides what kind of component a repo is. The night after
Klondike lists a repo, it is in the atlas too.

If your repo is part of OVOS but neither is right for it, open an issue in
[emkay-voice/ovos-atlas](https://github.com/emkay-voice/ovos-atlas/issues) and it can be added
by hand in `sources.yaml`.

## Making its page good

The atlas reads what is there. A few things in the repo make its page say much more:

| Add | And the page gets |
|---|---|
| a [`docs/bus.yaml`](04-docs-bus-yaml.html) | a line on what each message is for, its data and its reply – and a Health check against the code |
| entry points in `pyproject.toml` (or `setup.py`) | the right kind: TTS plugin, PHAL plugin, skill, … |
| a `description` in `pyproject.toml`, or GitHub's *About* | the line under its name |
| `settingsmeta.json` | its settings, with labels, defaults and choices |
| an icon: an `icon.png`, or an `<img>` as the first line of the README | its picture |
| `locale/` with your languages | its languages and intents |
| your repo on [OVOS Localize](https://openvoiceos.github.io/ovos-localize/) | a link to where it is translated |

Message names written out in the code are found best: `self.bus.emit(Message("my.skill.done"))`,
`self.add_event("my.skill.start", self.handle_start)`. A name built while the code runs is
listed as such; `docs/bus.yaml` can say what it becomes.

## Leaving it out

If you'd rather your repo isn't in the atlas, archive it, take the topic off, or open an issue
in [emkay-voice/ovos-atlas](https://github.com/emkay-voice/ovos-atlas/issues) – it goes on the
`skip` list in `sources.yaml` the same day.
