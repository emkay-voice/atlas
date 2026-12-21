# How it is made

Every night at a quarter to five (Danish time), a GitHub Action in
[emkay-voice/atlas](https://github.com/emkay-voice/atlas) does three things:

1. **Finds the repos.** Every repo of OpenVoiceOS and emkay-voice that isn't archived, and every
   repo [OVOS Klondike Mercantile](https://emkay.ai/klondike/) lists –
   the list is in [`sources.yaml`](https://github.com/emkay-voice/atlas/blob/main/sources.yaml).
2. **Reads them.** A shallow copy of each repo's default branch is read by a scanner. It reads
   the code as text and as Python's own syntax tree – **it never runs, installs or imports any
   of it**.
3. **Makes the pages** and publishes them here.

Nothing on the made pages is typed by hand. The few written pages – this one and the three
next to it – are the only ones a person writes.

## What is read from where

| What | Read from |
|---|---|
| package, version, licence, dependencies | `pyproject.toml` or `setup.py` |
| the kind of component (skill, TTS plugin, PHAL plugin, …) | its entry points – the same thing `ovos-plugin-manager` looks at |
| bus messages sent and heard | the Python code (its syntax tree) and JavaScript – also `SpecMessage.SPEAK` and the like |
| the `ovos.*` topics OpenVoiceOS' specifications define, the spec clause of each, and their old Mycroft-era names | [ovos-spec-tools](https://github.com/OpenVoiceOS/ovos-spec-tools)' `SpecMessage` and `MIGRATION_MAP` |
| what each message is for, and its data | the repo's own [`docs/bus.yaml`](04-docs-bus-yaml.html), then OpenVoiceOS' [message spec](https://openvoiceos.github.io/message_spec/) |
| settings a user can change | `settingsmeta.json`, `controlpanel.json` |
| settings read without a field | `self.settings.get(…)` and `self.settings[…]` in the code |
| intents, vocabularies, dialogs, languages | `locale/` – languages as standard tags (`en-us` and `en-US` are one), how many sentences each English intent expands to, and what `ovos-spec-lint` finds, all with ovos-spec-tools |
| where its texts are translated | [OVOS Localize](https://openvoiceos.github.io/ovos-localize/)' own list |
| configuration shipped | `mycroft.conf` files in the repo |
| what OpenVoiceOS' **stable**, **testing** and **alpha** channels install of it | the installer's constraints files in [OpenVoiceOS/OpenVoiceOS](https://github.com/OpenVoiceOS/OpenVoiceOS) (`constraints-stable.txt` …) |

Every message on a component's page links to the line of code it was found in, at the
commit that was read. **Hold the mouse over the link** and the lines around it show, as in an
editor. The same works for a message's name anywhere (what it does, who sends and hears it), a
component, a setting, a package on PyPI and a commit. **⇔ Wide view** at the top of the menu
gives wide tables the whole window.

## Who described a message

A message's description is taken from the first of these that has one:

1. **The repo's own `docs/bus.yaml`.** Tonight {{own_bus_yaml}} repos have one.
2. **OpenVoiceOS' message spec.** A page there describes one repo – `ovos_core.md` is
   ovos-core, `skills.md` is ovos-workshop – and {{from_spec}} repos are described that way. A
   message a page names has that description wherever it is used.
3. **ovos-spec-tools.** Each topic the specifications define has a comment there that says what
   it is for, and the clause that defines it (*OVOS-PIPELINE-1 §9.6*) is on the message's page.
4. **Nothing.** The message still shows, with who sends it, who hears it and where in the code.

Of the {{messages}} messages, {{described_msgs}} have a description tonight.

## One message, two names

OpenVoiceOS is moving its messages from the Mycroft-era names (`speak`,
`recognizer_loop:utterance`) to `ovos.*` names (`ovos.utterance.speak`, `ovos.utterance.handle`).
The bridge between them is `ovos-bus-client` 2.x with ovos-spec-tools: it sends a message under
both names, and runs a handler that hears both only once. The atlas reads which channels have the
bridge from their pins. Where it isn't, a message is heard only by the name it was sent with.

A message's page says its other name, and who sends and hears it counts both. A repo's page says,
for each pair, whether the repo uses the old name, both or only the new one, and whether that is
ready. Until stable has the bridge, ready means hearing both names and sending the old one: that
works on every channel, and the bridge sends the `ovos.*` name where it is. A repo that needs
ovos-spec-tools is installed only where the bridge is, so for it ready means the `ovos.*` names.

## What the code can't say

A message whose name is built while the code runs – `f"ovos.common_play.{skill_id}.play"`, a
name passed in from elsewhere – can't be read from the code. The scanner follows constants,
lists, loops and comprehensions of names, what a method returns, `match`/`case` on a message's
type, and f-strings it can work out (an unknown part is shown as `{…}`). What is left is listed
on the component's page under *Names made while running*; a repo's `docs/bus.yaml` can name
them.

## Health

When everything is read, the atlas compares:

- **the code with the description.** A message sent or heard in the code that its repo's
  description doesn't mention, and one the description mentions that the code no longer uses.
  Tonight **{{spec_missing}}** are missing from a description and **{{spec_stale}}** described
  but not seen in the code – often a message that moved to another repo, while the spec still
  names the old one.
- **senders with listeners**, across the whole ecosystem. **{{nobody_listens}}** messages are
  sent with nobody listening, and **{{nobody_sends}}** are listened for with nobody sending.
  Some are meant for something outside the ecosystem (a phone app, Home Assistant); some are
  leftovers.

- **`locale/` with the specs.** `ovos-spec-lint` checks every repo's `locale/` against
  OVOS-INTENT-1 and OVOS-INTENT-2: templates that don't parse, file names, slots that don't
  match. Each finding names the clause it breaks.

Everything is on the [Health](health.html) page, per repo. The atlas opens no issues
anywhere: it is a list for maintainers to use if they want to.

## The map

The map on the [front page](index.html) is every repo as a point, coloured by its family –
skills, pipeline, OCP and media, speech, PHAL and home, persona, GUI, libraries, apps. Three
kinds of lines join them:

- **bus messages** – the two send each other messages (thicker for more of them)
- **runs in** – a plugin runs inside a service: a skill in ovos-core, a TTS plugin in
  ovos-audio, a wake word in ovos-dinkum-listener, a PHAL plugin in ovos-PHAL. This is what
  the atlas knows about OpenVoiceOS, not something read from the code.
- **built on** – one depends on the other (`pyproject.toml`)

Choose a channel above the map – *as OVOS stable installs it* – and only what that channel installs
is left, with the version range it gets; the same choice is on the
[components](components.html#channel=stable) page. The ringed points are the services and core libraries. The layout is worked out when the atlas
is made (a force layout: lines pull, points push each other away, each family is drawn to its
own side), so the page only draws it.

## A map of some of it

A link can ask the map for some of the repos only. Another project can link to the atlas this way,
to show what is in it, without the atlas knowing anything about that project:

- `#only=a,b,c` names the repos, by repo or package name (`ovos-core[skills-essential]` is `ovos-core`).
- `#set=<url>` reads them from a JSON file instead: `{"title": "…", "only": ["…", "…"]}`.
- `#title=` gives the map a heading. It is shown as text.
- `&bare=1` shows the map alone, without the atlas' menu, for a page that opens it inside itself.

- `#turn=` plays a real sentence instead of a simulated one: an OpenVoiceOS with
  [ovos-xray](https://github.com/emkay-voice/ovos-xray) sends its `ovos.xray.turn` (the JSON, base64url).
  The map then shows that device's pipeline, the stage that took the sentence and how sure it was, the
  skill that answered and what it said.

The map then shows those repos, the services they run in, and the OpenVoiceOS services they talk with.
*Following a sentence* only matches the skills the link picked. A line above the map says how many
repos the link picked and leads back to the whole atlas.

## Following a sentence

Above the map you can write a sentence – *what time is it* – or pick one of the examples, and the
map plays its way through OpenVoiceOS step by step: the wake word and VAD in the listener, speech
to text, over the bus to ovos-core, the pipeline plugins in their order, the skill that takes it,
its answer to ovos-audio, text to speech, and the end-marker. Each step names its bus messages,
linked to their pages.

**It is a simulation, made from what the atlas has read – no OpenVoiceOS runs.** The plugins are
the defaults in ovos-config's `mycroft.conf`, the pipeline order is each channel's (from
[OVOS Klondike Mercantile](https://emkay.ai/klondike/)'s channel tests, testing unless you pick
another), and which skill answers is a word match between your sentence and every sentence each English
intent's own `.intent` templates unfold to (`(a|b)`, `[maybe]`, `{slot}`, as ovos-spec-tools' expand
does), unfolded in your browser. OVOS' real matchers, padatious and
adapt, decide differently in the details, so the panel shows the closest guesses with their score.
A real OVOS would never have every skill installed anyway.

You can follow a sentence in every language that has at least a fifth as many intents as English, which
is most of the larger languages and the Nordic ones. The atlas picks your browser's language when it has it.
The skills' own templates in that language are fetched when you pick it, and the picker shows how much of
the skills each language covers. A language that has come less far sends more sentences on to common
query or the fallback, which tells you how far its translation has come.

Everything that decides the outcome comes from that language's own data:

- The small words that say little about which skill is meant ("the", "jeg", "mig") are counted from
  its templates.
- "Stop" is judged by ovos-core's stop sentences in that language, and "play" by the OCP plugin's play
  sentences.
- Only the question words that send a sentence to common query come from a small table. In a language
  not in the table, a sentence ending in "?" counts as a question.
- 🎲 takes a sentence from that language's own skills.

**Compare with a channel** follows the same sentence on a second OVOS channel. It shows the two pipelines
side by side and who takes the sentence on each.

## Each repo's page

A card at the top shows the repo at a glance. Each tile leads to the section that says more:

- its Health and ovos-spec-lint
- whether its message names are ready for the `ovos.*` names
- whether it has a `docs/bus.yaml`
- whether other skills share its sentences
- its languages
- the three OVOS channels
- its last commit

**On OpenVoiceOS' channels** compares today's version with the range each channel installs: inside it, newer
(the channel has not caught up) or older. It also checks whether what the repo asks for in
`pyproject.toml` fits the versions that channel pins. This check reads the version numbers only;
nothing is installed. Code on `main` often needs newer libraries than stable has, so that is shown as
waiting, not as an error.

**The ovos.\* names** lists each message it sends or hears that has a Mycroft-era and an `ovos.*`
name (ovos-spec-tools' migration map): which of them it uses, and whether that is ready or what to change.

**What you can say to it** unfolds each English intent into its sentences. When another skill has the
very same sentence, it names the skill. Slots count as alike, and sentences with fewer than two real
words are left out. Which skill answers such a sentence then depends on the pipeline.

The settings come with a still picture of their control-panel page. The dependencies can be unfolded
step by step, both what it is built on and what is built on it.

## Released

Whether a package is on PyPI, and its newest stable and pre-release, come from
[OVOS Klondike Mercantile](https://emkay.ai/klondike/), which asks PyPI about every package it lists
every three hours. PyPI itself is only asked about the packages Klondike doesn't list. Next to the
version in today's code, that shows whether the code is released or waits for a release.

## The ecosystem

[The ecosystem](ecosystem.html) looks at everything at once:

- intents in different skills that match the same sentence
- what each OVOS channel installs, and what is *held back* (the range lets today's version in, but its
  requirements don't fit the channel's pins, so pip takes an older release) or *ahead*
- for each OpenVoiceOS specification, the repos whose message names are ready and those with something to change
- message data keys that don't match their description
- how much of the skills each language covers
- the numbers night by night

## Night by night

Each build keeps a short snapshot of every repo and compares it with the night before. It notes new and
gone repos, versions, the messages they send and hear, Health, lint, old names, dependencies,
channels and languages. [Changes](changes.html) shows the last 60 nights, and each repo's page shows
its own.

There are Atom feeds for [everything](feeds/all.xml), one for each owner and one for each repo, linked
from its page. A ☆ on a repo's page keeps it in your browser, with no account and nothing sent anywhere,
and the front page then shows what changed in your repos since your last visit.

## Data for other tools

[`api/`](api/index.json) is the atlas as JSON, remade every night:

- [`api/repos.json`](api/repos.json) has every repo in short.
- `api/repos/<name>.json` has all the atlas knows about one repo.
- There are also [`api/messages.json`](api/messages.json), [`api/channels.json`](api/channels.json) and
  [`api/changes.json`](api/changes.json).

Each repo also has [shields.io](https://shields.io) badges for its health, its OVOS channels and PyPI. Its
page has the markdown under *Badges for its README*.

[ovos-prospector](https://github.com/emkay-voice/ovos-prospector) brings the atlas and
[OVOS Klondike Mercantile](https://emkay.ai/klondike/) together as answers. You can use it as an MCP
server (`pip install "ovos-prospector[mcp]"`), from Python, or by voice through
[ovos-skill-prospector](https://github.com/emkay-voice/ovos-skill-prospector). It answers which skill
would take a sentence, which OVOS channel a device's packages belong to, how a skill is doing and what
is new. Klondike's cards show what the atlas read too.

The older files are still there:

[`family.json`](family.json) holds every message, component and setting in short – what the
pop-ups say. A tool, an editor or a skill can fetch it and explain OVOS without the network
once it has a copy. [`search.json`](search.json) is the search index, [`universe.json`](universe.json) the map, [`sim.json`](sim.json) what following a sentence needs, and
[`repos.json`](repos.json) the page of each repo (owner/repo → page), and [`data/changes.json`](data/changes.json), [`data/stats.json`](data/stats.json) and [`data/snapshot.json`](data/snapshot.json) the nights.
