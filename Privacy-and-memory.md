Paths below are relative to the runtime user unless absolute. Treat the user profile as private. Installed storage can persist across calls. The default live USB session is temporary.

| Data | Owner and location | Handling |
| --- | --- | --- |
| Call chronology and reviews | [journal.py](https://github.com/hooperalex/thomos-updates/blob/v28/src/journal.py), `~/.jarvis-history/events.sqlite` | Search by session, task or page. History, transcripts and recordings may contain personal material |
| Saved items and tasks | [records.py](https://github.com/hooperalex/thomos-updates/blob/v28/src/records.py), `~/.jarvis-history/todos.sqlite` | Stable IDs distinguish a record from its current row number |
| Inbox and notifications | [events.py](https://github.com/hooperalex/thomos-updates/blob/v28/src/events.py), `~/.jarvis-events/` | Local event sources can contain private content |
| Camera and profiles | [faces.py](https://github.com/hooperalex/thomos-updates/blob/v28/src/faces.py), `~/.jarvis-faces/profiles.json` | Camera access and identification depend on device and configuration. Treat face data as sensitive |
| Logins and API access | [vault.py](https://github.com/hooperalex/thomos-updates/blob/v28/src/vault.py), [test_key.py](https://github.com/hooperalex/thomos-updates/blob/v28/src/test_key.py) | The login vault and API-key files have different protections. Never publish a configured image |
| Layout definitions | [widgets.py](https://github.com/hooperalex/thomos-updates/blob/v28/src/widgets.py), `~/.config/thomos/templates/` | Local JSON files contain roles, keys and labels. Keep sample personal data out of the file |

Live conversations send audio to OpenAI. Camera or screen tools can provide images. Call reviews and workers may send context to external services. Local storage does not imply local-only processing. The public download has no bundled pilot reporting credential. Check which integrations are enabled before using personal data. Never include raw call logs, profile data, keys or a configured disk image in public issues.
