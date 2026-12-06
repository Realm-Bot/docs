---
label: "/language"
description: "Choose or reset the language for Realm Bot replies in Discord."
order: 90
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# `/language`

Choose **English (US)**, **Spanish (Spain)** or **German** for translated Realm Bot replies. A server preference takes precedence over a personal preference. If neither is set, Realm Bot uses a supported Discord language, falling back to English (US).

| Command | Effect |
| --- | --- |
| `/language user <locale>` | Set your personal preference. It applies where the server has not selected a language. |
| `/language guild <locale>` | Set the preference for this Discord server. Requires **Manage Server**. |
| `/language reset <target>` | Choose **user** to remove your personal preference or **guild** to remove the server preference. Resetting the server preference also requires **Manage Server**. |

If Realm Bot cannot find your account when setting a personal preference, [link your account](../../setup.md) and try again. Changing the bot's language does not change Discord's interface language.
