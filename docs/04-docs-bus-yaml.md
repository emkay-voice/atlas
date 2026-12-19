# docs/bus.yaml

The code shows *which* messages a repo sends and hears. It can't show what they mean, what
their data is, or what a name built while the code runs becomes. `docs/bus.yaml` is a small
file in the repo that says that, in the repo's own words.

Because it lives next to the code, it changes in the same commit as the code. The atlas reads
it every night and compares it with the code – so it is a description that is checked, not one
that quietly gets old. Tonight {{own_bus_yaml}} repos have one; every
[Emkay](https://github.com/emkay-voice) repo that uses the bus does.

## An example

```yaml
# docs/bus.yaml
about: The kitchen timer – counts down and rings
emits:                          # what this repo sends
  ovos.timer.done:
    when: a timer has run out
    data:
      name: "the timer's name, as the user said it"
      seconds: how long it ran
listens:                        # what this repo hears, and does with it
  ovos.timer.start:
    does: starts a timer
    data:
      seconds: how long
      name: optional – a name to say when it rings
    reply: "{ok, id}"
  ovos.timer.{id}.cancel:       # a name built while running, written as a pattern
    does: stops one timer
  speak:                        # OpenVoiceOS' own messages it uses are listed too
    does: nothing – listened for to lower the ringing while OVOS speaks
```

## The keys

| Key | Under | Means |
|---|---|---|
| `about` | the top | one line on what the repo does on the bus |
| `when` | `emits` | when the repo sends it |
| `does` | `listens` | what the repo does with it |
| `data` | both | the data: `{key: meaning}`, or one line |
| `reply` | `listens` | what the answer (`<message>.response`) carries |
| `example` | both | one whole message as JSON |

Only `when` and `does` are needed; the rest when it helps. A part of a name written in `{…}`
is a pattern: `ovos.timer.{id}.cancel` stands for `ovos.timer.3.cancel` and every other.

## Where descriptions come from

The atlas takes a message's description from the repo's own `docs/bus.yaml` first, then from
OpenVoiceOS' [message spec](https://openvoiceos.github.io/message_spec/), which describes
ovos-core, ovos-audio, the listener, ovos-workshop and some PHAL plugins page by page. A
`docs/bus.yaml` in one of those repos adds to the spec's page, message by message, and its
own text wins.

## Drafting one

You don't have to start from nothing. With a copy of the
[technical manual's tools](https://github.com/emkay-voice/technical-manual):

```sh
python tools/draft_bus.py ~/path/to/your-repo          # prints a draft
python tools/draft_bus.py ~/path/to/your-repo --write  # writes docs/bus.yaml
```

The draft has every message the code sends and hears. Where the repo's own Markdown already
describes a message in a table (a row that starts with the message in backticks, as the message
spec does), the text and data are taken from there; the rest says `TODO`. Read it through, fill
in the TODOs, and commit it.

## What Health checks with it

| Finding | Means |
|---|---|
| sent / heard in the code, not in the description | a message is missing from `docs/bus.yaml` or the spec's page |
| in the description, not seen in the code | an old message – or one the code builds while running |
| with no description | `when` / `does` is missing or `TODO` |
| sent, but nobody in the ecosystem listens | may be right: meant for something outside OVOS |
| heard, but nobody in the ecosystem sends it | may be right: sent by a GUI, an app or the user's own automations |
| not described yet | the repo uses the bus and has neither a `docs/bus.yaml` nor a page in the spec |
