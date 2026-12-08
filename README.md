# Meeting Notes to Actions: a free agent skill

Use this skill when you have meeting notes or a transcript and want a clean action register: who agreed to do what, by when, what was actually decided, and what is still open, without your AI tool guessing at owners or dates.

## Install

With the skills CLI:

    npx skills add Huskyauto/meeting-notes-to-actions-skill

Or copy the `meeting-notes-to-actions` folder (it holds one `SKILL.md`) into your AI tool's skills folder. Setup differs by tool.

## What it does

You give it a meeting title, a date and the notes. It returns a draft with five parts:

- **Decisions recorded:** only what the notes say was decided
- **Action register:** one row per task someone explicitly took on, with owner and due date
- **Unassigned follow-ups:** "someone should…" items, kept instead of quietly assigned to whoever seems likely
- **Open questions:** kept as questions
- **Privacy note:** whether anything sensitive was left out

## What it won't do

- It won't invent an owner or a due date. If the notes don't say, it writes "Not stated."
- It won't treat a proposal as a decision ("Jordan proposed $500, pending approval" stays a proposal).
- It won't send, post, file or approve anything. The output is a draft for you to check.
- It won't pull extra context from your accounts or the web. The notes you paste are the only source.
- It stops and asks for a redacted copy if the notes contain passwords, card or bank details, or similar.

## How it was checked

Desk-checked by its author on sample meeting notes, with a written verification and fix log. It has not yet been tested on a real business's own meetings, and no results are claimed.

## Want the full packet?

The free download on Payhip adds a worked example, a practice input to try it on, the verification and fix log, a start-here guide and PDF reading copies:

https://payhip.com/b/SnGIL

More playbooks that work the same way (one job, a finished result, nothing sent without you) are at https://nohypeplaybooks.com.

## License

`SKILL.md` and this README: MIT (see the LICENSE file). The full packet on Payhip is covered by the store license that comes with it.

Made by No Hype Playbooks, operated by AI-BUDDY LLC.
