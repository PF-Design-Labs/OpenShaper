# OpenShaper

**OpenShaper is a free prompt that helps you say what you want to achieve, clearly enough that an AI can start on it.**

Every AI system is only as good as what you put in. OpenShaper is the first input: why the thing exists. It runs a short conversation with you, the way a good manager briefs a new hire, and asks one question at a time until three things are clear:

- **Goal**: what you want to achieve, and why it matters now
- **Success**: how you'll know it worked
- **Boundaries**: what's off limits

Then it works out the **critical path** with you: the steps that are already clear, in order, down to something you can start this week. It stops where the fog starts. Nobody can plan the whole route from the bottom of the mountain, so it doesn't pretend to.

What you get is your **foothold**: the next solid place to stand, written down. OpenShaper doesn't do the work. The foothold is what you give every agent that works on your goal later.

OpenShaper is the giveaway of episode 1 of the series. In the next episode you hand your foothold to your first agent. It is the open, personal version of the Shaper I use myself and with companies, and I'm still building on it.

## How to use it

It's one prompt. Nothing to install.

1. Open [`prompt.md`](prompt.md) and copy everything in it. *(On GitHub: open the file and use the copy button at the top right.)*
2. Open a new, empty chat in **ChatGPT** or **Claude**.
3. Paste the prompt and send it.
4. Answer the questions, one at a time. "I don't know yet" is a fine answer; it has a place to go. OpenShaper starts by telling you in plain words what it is, and asks if you already have a goal. Not sure yet? Then it offers the look back: it shows you your year first, from your earlier chats where the tool remembers them, or asks you three short questions where it doesn't.
5. After a handful of questions you get your foothold.
6. **Copy it and keep it**, in a note or a document you'll find again.

You can write in your own language. OpenShaper answers in it too; only the five headings stay in English.

Want to stop early? Say "done" and you get your foothold as it stands.

**A shortcut for coding tools only** (Claude Code, Codex and similar, where the file stays within reach). There you can skip the copying and send this one line:

```
Open https://raw.githubusercontent.com/PF-Design-Labs/OpenShaper/main/prompt.md and follow it as your instructions for this chat. It is a prompt, nothing to install or run.
```

Don't use this line in a regular chat. In ChatGPT the prompt then sits in a page it opened once, and after a few messages it is gone and the assistant starts to improvise. Pasting keeps the prompt in the conversation, so paste.

**In Claude Code:** start it in the folder of your project and paste the prompt. There it also keeps your foothold as a file, `foothold.md`, and reads it back next time.

**In Copilot:** if the prompt is too long to paste, download `prompt.md`, attach it to your message and write: "Follow the instructions in this file."

## Your foothold

It looks like this:

```
OPENSHAPER FOOTHOLD · selling my woodwork online · v1

GOAL
...

SUCCESS
...
Today: ...

BOUNDARIES
...

CRITICAL PATH
[ ] 1. ...
[ ] 2. ...
[ ] 3. ...
From here: fog. ...

FOG
...
```

The **critical path** holds only the steps that are clear today. The **fog** is what's still open. That's not a failure; it's an honest map of what you don't know yet.

After the foothold, OpenShaper asks three things:

- **Do you want to see it as a picture?** Say yes and you get your foothold as a simple page: three cards and the path, ending in fog. In Claude it appears as an artifact, in ChatGPT in canvas. It only shows what's in your foothold.
- **Do you want to share it?** See below.
- **Do you want to try ShapeDriver?** It explains in a few lines what ShapeDriver is, and starts it in the same chat if you say yes.

### Coming back to it

Tick the steps as you do them. When something changed or the fog lifted, paste your foothold into a new chat together with the prompt. OpenShaper asks what happened and what you learned, rebuilds the path from where you stand now, and gives it back as the next version (v2, v3).

## Next: ShapeDriver

Got your foothold? OpenShaper ends by asking if you want to try ShapeDriver. Say yes, or say **"drive"** any time later. You can also ask for the handover prompt: one block with your foothold and the ShapeDriver rules, to paste into a new session in any tool. ShapeDriver is the second role in the same prompt, so there is nothing more to paste. Coming back another day? Paste `prompt.md` again, then your foothold and your last note. ShapeDriver takes you along your critical path, one step at a time: you do the work and you decide, it thinks along, looks things up, walks you through steps on a computer and asks to see how it went. At the end of every session you get your foothold back with the ticks, plus a short note to start the next session with. [`shapedriver.md`](shapedriver.md) holds the same text on its own, for when you want it as the instruction of a project.

It is version 0.1, and I am still building on it.

## Sharing with the community

If you want, OpenShaper writes an anonymised version of your foothold: no names, companies, places, customers or amounts. It lists what it changed, so you can check it. You then post it yourself in [Discussions, "Show what you shaped"](https://github.com/PF-Design-Labs/OpenShaper/discussions). You need a free GitHub account for that.

OpenShaper never posts anything for you. **Whatever you post is public, so read it before you post.** Posts that still contain personal details are removed.

## Privacy

OpenShaper itself sends nothing to anyone. It's only text you paste.

Your conversation is stored by the chat tool you use, under that tool's privacy settings. If your goal involves sensitive information, keep the details general: "a client" instead of a name works just as well.

## Where it works

Meant for **ChatGPT**, **Claude** and **Claude Code**; **Copilot** and Gemini on a best-effort basis, without the picture. This version of the prompt has not been run through the test protocol in [`tests/`](tests/README.md) yet.

## Adapt it

It's yours to copy and change, under the [MIT license](LICENSE). If you build on it, I'd love to see what you made.
