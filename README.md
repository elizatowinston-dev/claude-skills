# Claude skills

Small, free skills for Claude that anyone can use. Each skill is one folder with a `SKILL.md` file inside.

## Skills

| Skill | What it does |
| ----- | ------------ |
| [log-summariser](log-summariser) | Turns long terminal output (tests, lint, build, Git, npm) into a short diagnosis with the exact next command. Also shows how to paste less. |

## How to install a skill

1. Click the green **Code** button, then **Download ZIP**, and unzip it.
2. Zip the skill folder you want (for example `log-summariser`) so that the folder itself is at the top of the zip.
3. In Claude, go to **Customize**, then **Skills**, upload the zip and switch the skill on.

Skills work on the Free plan too, but code execution must be turned on in your settings.

Read a skill before you turn it on. A skill is only a text file of instructions, and these ones contain no keys, passwords or personal data.

## Add your own

Make a folder named after your skill, put a `SKILL.md` inside it with a `name` and a short `description` at the top, and open a pull request.

## Licence

MIT. See the LICENSE file.
