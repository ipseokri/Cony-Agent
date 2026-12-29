<img src="cony/icon.png" width="96" alt="Cony, a small brown pixel squirrel seen from the front">

# Cony

Cony is a coding agent for the terminal and for VS Code. It reads your project, edits files and runs commands, and you decide what it may do.

This repository holds the pictures and the description of Cony. The source code and the installers are not here.

<img src="vscode/1.8.8/review-edit.gif" width="880" alt="A file diff beside the chat, with a card to allow or refuse the edit">

## The character

<img src="cony/spin.gif" width="195" alt="Cony turns around once and stands still again">

Cony is a squirrel. A squirrel packs food into its cheeks and saves it for later. Cony treats your tokens the same way: it saves them wherever the system can, so you do not have to watch every request yourself.

It is drawn in one colour, and its eyes are holes, so the background looks through them. It is that simple because it has to fit in a terminal, where it is ten characters wide and three lines high.

When you start Cony in the terminal, it turns around once and then stands still. In VS Code, its face is the icon.

## What we care about

**Saving tokens is the system's job.** You should not need special prompts or habits for it. Cony shows what you use and what it costs.

**The terminal and VS Code belong together.** Both share your permission rules and saved sessions.

**You choose the model.** Pick a model for each chat. Sign in with GitHub Copilot, or use an API key for Claude or for an OpenAI-compatible server.

**You decide what it may do.** Cony can ask before each edit, edit on its own, only plan, or work without asking. You can read every edit before it happens and go back to an earlier point later.

**It runs on your computer.** The conversation, with the code Cony has read for it, goes to the model provider you choose.

## In VS Code

**Comment on a plan before it runs.** Select words in the plan, write a comment, and send your comments back or accept the plan.

<img src="vscode/1.8.8/plan-comments.gif" width="880" alt="A plan opened as a document with comments on selected words">

**Go back, with your files.** Rewind the code to one of your earlier messages, or start a new session from there.

<img src="vscode/1.8.8/rewind.gif" width="880" alt="The menu on an earlier message and the list of files that will be put back">

**Several chats at once.** The session list shows which chat waits for your answer.

<img src="vscode/1.8.8/sessions.gif" width="880" alt="Chats in editor tabs and a session list that shows Needs input">

## License

[Apache License 2.0](LICENSE)
