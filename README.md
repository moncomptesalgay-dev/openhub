<img src="images/banner.svg" alt="OpenHub" width="100%">

OpenHub is a Windows app that puts Claude, ChatGPT, Gemini and DeepSeek on the same project. You explain what you want once. One model plans the work, the others share it out, and you can follow along or go do something else.

It runs on the subscriptions you already have, through each provider's official tools. There is no pay-per-use billing to keep an eye on.

<img src="images/discussion.webp" alt="A project in OpenHub: the coordinator hands out the work, two missions are finished and two agents are still busy" width="100%">

## One request, several pairs of hands

Take the project in these screenshots. The request was one sentence: make a playable version with waves of enemies.

The coordinator turned it into missions, each with a goal, an owner and a way to check the result. Gemini wrote the waves. GPT read the code afterwards and found that an enemy falling off the map would block the game. Claude is animating the enemies while GPT builds the score display.

Agents can write to each other, ask you a question, or say that they are stuck. When one reaches its usage limit, its mission waits or moves to another model.

<img src="images/plan.webp" alt="The plan: five missions, who is doing each one, and what it has used so far" width="100%">

## Leave it running

Full auto keeps the team working without you, for as long as you decide. It ends with a report that separates what was checked, what was not, and what is still missing.

## See every change, undo any of them

Each file change is tied to the mission that made it. Read the diff, and if you don't like it, roll back that mission alone.

When several agents write at the same time, each one can work in its own copy of the project. Conflicts are shown to you, never merged by force. All of this history lives in OpenHub's own folder, so your Git repository is left alone.

<img src="images/files.webp" alt="The changes made by one mission, line by line, with a button to roll it back" width="100%">

## Blender, Unreal Engine and Tripo

Agents can work inside the tools you make things with. They model and render in Blender, and they compile, launch and test a game in Unreal Engine 5.9. With a Tripo Studio subscription they can also generate 3D models, and OpenHub asks before spending any of your Tripo credits unless you turn that off.

## When you only have a question

Open a chat with a single model. If the idea grows, turn the chat into a project and bring in the others.

<img src="images/chat.webp" alt="A simple chat with Claude about game difficulty" width="100%">

## Works with

| Model | Runs through | You need |
| --- | --- | --- |
| Claude | Claude Code | A Claude subscription |
| ChatGPT | Codex | A ChatGPT account |
| Gemini | Antigravity CLI | A Google AI subscription |
| DeepSeek | Claude Code, connected to dl.new | A dl.new plan |

You don't need all four.

## Your accounts and your files

You sign in on each provider's own website, so OpenHub never sees your passwords. API keys already present on your computer are hidden from the agents, which keeps them from running up a bill.

There is no OpenHub server. Projects, history and logs stay on your computer, and the models receive what they need to do the work, just as they would in their own apps.

Signing in to OpenHub with Google or GitHub is optional. It does one thing: show which of your other computers have the app open. The [privacy policy](https://moncomptesalgay-dev.github.io/openhub/confidentialite.html) is short and says exactly what is stored.

## Where it stands

OpenHub is in active development and is not available to download yet. It runs on Windows, and the interface is in French. This repository holds the project's public page, not its source code.

<sub>The screenshots show a demo project with sample data. OpenHub is an independent project and is not affiliated with Anthropic, OpenAI, Google, DeepSeek, dl.new, Epic Games, Blender or Tripo.</sub>
