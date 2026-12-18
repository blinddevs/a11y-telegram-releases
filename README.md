This repository hosts installable builds of the accessible Telegram client only; the source code remains private, and the app is free.

## directory.json

`directory.json` is not documentation. The shipped app fetches it, at startup, from

    https://raw.githubusercontent.com/blinddevs/a11y-telegram-releases/main/directory.json

so it has to stay on the `main` branch, at that path, with that name. Renaming, moving or deleting it, or re-creating this repository, breaks the directory in every installed copy of the app. Edit the file in place instead.

It holds:

- `schema_version` (currently 1), `generated_at`, `verified_on` and a `note` saying how the entries were checked.
- `categories`: 8 entries of `id` and `label`. Every entry's `category` must match one of these ids.
- `entries`: 44 channels, groups and bots. Each has `id`, `name`, `kind` (`channel`, `group` or `bot`), `username`, `link`, `description`, `category`, `language`, `members`, `last_post` and `verified_on`.

Two things the app has to cope with, because the data has them: `last_post` is null for channels and bots with no visible post list, and a private group has no username, so its `link` is an invite code rather than `https://t.me/<username>`.

After editing, check the file still parses and that every `category` matches a category id:

    python3 -c "import json;d=json.load(open('directory.json'));ids={c['id'] for c in d['categories']};bad=[e['id'] for e in d['entries'] if e['category'] not in ids];print(len(d['entries']),'entries,',len(bad),'with an unknown category',bad)"
