![Cerebrex · Portable coding skills](cover.png)

Cerebrex gives your coding assistants a shared way to plan changes, save progress and pick up unfinished work. Each skill is a Markdown file you can edit.

[Task Contract](skills/task-contract/SKILL.md) · [Handoff](skills/handoff/SKILL.md) · [Resume](skills/resume/SKILL.md) · [Install](#install-only-what-you-want)

## One bug, two assistants

You’re building a meeting app. Maya asks, “Who can send the slides?” The app assigns the task to Maya. She never volunteered.

**Friday afternoon** · You ask your assistant to plan a fix.

> Only assign the task if someone volunteers. How would you test that?

[Task Contract](skills/task-contract/SKILL.md) spells out what should change and how to tell if it worked. With no reply, the task stays open. If Sam says “I’ll do it,” it goes to Sam. You can stop at the plan.

**Before you close the laptop**

> Save the plan and the two test cases for Monday.

[Handoff](skills/handoff/SKILL.md) asks your assistant to write a project note. It follows your project’s existing convention or uses a section in `STATUS.md` at the project root.

![From Friday to Monday](deck.png)

**Monday morning** · You open the same project in a different tool.

> Pick up where we left off. Write the tests first.

[Resume](skills/resume/SKILL.md) checks the note against the current files. The new assistant needs access to the project and the skill. It doesn’t need Friday’s chat.

## Install only what you want

Copy any folder from [skills](skills) into the directory your assistant reads. Each folder works on its own.

Or save [cerebrex.mjs](cerebrex.mjs) in your project and use Node.js. Preview the changes first, then install your selection.

```sh
node cerebrex.mjs --dry-run --skills resume,handoff
node cerebrex.mjs --skills resume,handoff
```

Run `node cerebrex.mjs` for all three. The default destination is `.agents/skills/`. Use `--target path/to/skills` for a different folder. The installer leaves existing edits alone and stops on conflicts.

Some tools pick up skills from your request. Others need you to select the skill by name. If you switch machines, bring the note along with your project.

## What happened when you tried it?

[Email me](mailto:hey.cerebrex@gmail.com?subject=Cerebrex%20feedback) the tool you used, what you asked for and what surprised you. A short example is enough. Leave out private code and client details.

[MIT license](LICENSE) · [Sponsor the work](mailto:hey.cerebrex@gmail.com?subject=Sponsoring%20Cerebrex)
