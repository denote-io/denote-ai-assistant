# AI assistant

## Purpose

Ask questions about your notes, with links to the notes an answer comes from, and
get suggested changes that you review before they are written.

## Enablement and permissions

Disabled by default. The plugin requests one isolated permission, **Assistant**,
which only lets it register the **Assistant** panel. Denote itself reads notes,
talks to providers, and writes accepted changes. The downloaded plugin code never
receives notes, questions, answers, or keys, and has no network or file access.
Enabling the plugin does not contact any provider.

## Usage

Open **Assistant** in the activity rail, or run **Ask about this note**,
**Ask the vault**, or **Rewrite selection** from the command palette.

Choose a provider and a model first, under **Settings** in the panel:

| Provider | What you need |
| --- | --- |
| Ollama | Ollama running on this computer, with a model pulled |
| ds4 or another OpenAI-compatible server | The server address, and a key if it asks for one |
| Anthropic, OpenAI, or Google Gemini API | An API key; the provider bills you for use |
| Claude subscription | Claude Code installed, and `claude auth login` run once in a terminal |
| ChatGPT subscription | Codex installed, and `codex login` run once in a terminal |

**Check** tests the connection and loads the list of models. Each vault has its
own provider and model.

**Ask about** sets what the assistant may read: this note, the selected text,
chosen files, or the whole vault. Numbers in an answer open the note they come
from. You can limit the search to some folders and exclude files that must never
be read.

### What leaves your computer

With a provider marked **On this computer**, nothing does. Before a **Remote**
provider receives anything, Denote shows the provider, its address, and the
notes, and asks you. Your choice is remembered for that vault; later questions
can send other notes. Choose **Stop allowing** in the settings to take it back.
An encrypted vault asks separately, because the provider receives readable text.
Claude and ChatGPT subscriptions cannot be used with an encrypted vault.

### Suggested changes

Set **Result** to **Suggest changes**. Denote shows every edit, new note, or move
before it happens and writes only what you accept. If a note changed in the
meantime, the change is refused and you can compare again. Accepted edits appear
in the note's history, so you can restore the earlier text.

Answers can be wrong. Check them against the linked notes.

### Chats, keys, and removal

Chats and the search index stay on this computer, outside the vault, and are
encrypted for an encrypted vault. **Save as note** puts a Markdown copy in the
vault. Delete one chat or all of them under **History**. API keys are kept in the
operating-system keychain.

## Settings

All settings are in the **Assistant** panel under **Settings**: providers and
keys, the model for this vault, folders to search, excluded files, search by
meaning, and the providers you allowed. The plugin has no other settings.

## Disable behavior

Disabling the plugin stops running requests and deletes the search index.
**Delete saved data** also deletes chats and settings, and **Delete credentials**
deletes the keys. Your notes are never changed or removed.

## Troubleshooting

- **The server is not running:** start Ollama or your local server, then choose
  **Check** in the settings.
- **The model is missing:** pull it with your local server, or choose another one
  with **Load models**.
- **Sign-in needed:** run `claude auth login` or `codex login` in a terminal, or
  enter a new API key.
- **Too much text:** ask about fewer notes, or raise the context size under
  **Limits and prices** if your model supports it.
- **A change cannot be used:** the model quoted text that is not in the note, or
  the note changed. Choose **Compare again**, or ask again.
