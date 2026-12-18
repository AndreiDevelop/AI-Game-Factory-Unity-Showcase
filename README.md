# 🏭 AI Game Factory for Unity

**Take a game idea to its first playtest, or add a feature to a Unity project you already have.**

Describe what the player should be able to do in your game. From one Codex chat, a coordinator assigns the work to specialist agents. You can inspect the resulting Git commit and see what passed, what failed and what still needs a playtest.

**14 agents · 42 skills · Multiple Unity projects · Optional Notion tracking**

[🚀 Scenarios](#seven-core-scenarios) · [🗺️ How it works](#how-it-works) · [🎮 Unity example](#a-nighttime-farm-in-unity) · [💬 Example prompts](#example-prompts) · [📋 Notion](#notion-tracking) · **[Get pricing and access](#pricing-and-access)**

## Current capabilities and roadmap

| Area | What works today | What still needs to be connected |
|---|---|---|
| **Coordination** | The Game Director tracks tickets, manages questions, checks results and hands off work. | Select one of the [seven scenarios](#seven-core-scenarios) and switch between them as the project evolves. |
| **Research** | Research compares similar games and proposes a hypothesis to test. Marketing analyzes social media posts. | Give the game designer two separate reports, one from Research and one from Marketing. |
| **Concept** | The team brainstorms ideas, develops a concept and writes a game design document (GDD) and a plan. Estimates are available on request. | Hand off the design documents together with the criteria for evaluating the market test. |
| **Production** | Specialists handle programming, art, audio, DevOps and QA. Independent reviewers flag work that needs revision. | Have one Production Director coordinate the team and schedule repeat tests after release. |
| **Publishing** | The Publisher prepares materials for CrazyGames, Playgama, itch.io and Y8. DevOps prepares the build. | Submit the game, track platform review, verify the public build and publish updates. |
| **Marketing** | The team studies examples, drafts posts, creates shot lists and produces and reviews videos. | Maintain a content calendar, publish regularly, record streams and collect audience feedback. |
| **Analytics** | The Factory recommends metrics to track and platforms to target. | Have an Analytics Director collect data by game version and report the findings to guide the decision on a Steam release. |

![Five Unity views of a nighttime farm, from the initial layout request to the local QA findings](docs/images/farm-workflow.gif)

*20 seconds of annotated Unity screenshots from a farm prototype. [See what QA checked](#a-nighttime-farm-in-unity).*

## Seven core scenarios

Tell the Factory where you are in development and what you want to achieve. Pick the prompt closest to your situation.

| # | Scenario | Your prompt | Target outcome |
|---|---|---|---|
| 01 | **Market Research** | “What kind of game is worth building right now?” | A shortlist of promising game ideas backed by market research |
| 02 | **New Game** | “Let’s make a new game.” | A game developed from the initial concept through a first test of player demand |
| 03 | **Idea Validation** | “I have a game idea. Is it worth pursuing?” | An assessment of the idea’s strengths and risks, plus a refined concept |
| 04 | **Rapid Prototype** | “I have a concept. Let’s prototype it.” | A playable prototype of the core gameplay loop |
| 05 | **Existing Game** | “Let’s keep working on my existing game.” | A review of the current build and the next round of improvements |
| 06 | **Steam Production** | “Let’s get my game ready for Steam.” | A commercial build prepared for release on Steam |
| 07 | **Live Operations** | “My game is live. Let’s keep it growing.” | Game updates, promotional campaigns and analysis of player behavior |

## How it works

The diagram shows the planned structure of the five teams. The [roadmap](#current-capabilities-and-roadmap) shows which parts already work.

![Planned teams under the Game Director include Game Design, Production, Marketing, Publishing and Analytics. Each team lists its responsibilities.](docs/images/game-director.png)

### From idea to playtest

**Your idea → approved plan → Unity changes → review and QA → your playtest**

If you already have a design document, the planner can work from it. If you know exactly which bug to fix, start with a single ticket.

| What you do | What the Factory does | What you get |
|---|---|---|
| 💡 Describe the first minute of play | A designer turns the idea into player actions and rules. You decide which ones to keep. | A brief and a game design document (GDD) |
| 🗺️ Choose what to build first | The planner identifies dependencies and writes a check for each requirement. Ask for an estimate if you need one. | A plan you can approve, trim or reorder |
| 🛠️ Approve the scope | The coordinator assigns separate tickets for code, art, audio or other work the feature needs. | Changes in a separate copy of the game, based on a known commit |
| 🔍 Ask what happened in Unity | A separate reviewer checks C# changes. QA checks the same revision against the ticket. | Observations and evidence for each requirement, or a specific blocker |
| 🎮 Play the result | The coordinator records your feedback and the next change. | A decision about what to keep, revise or ship |

When you request an implementation plan, tell `$game-agent` how you want to work. Choose **sequential** to check and integrate each task before the next one starts. Choose **parallel** to let independent work overlap. For example, an artist can prepare a wagon while a developer works on inventory. One person or agent at a time edits the shared scene.

### What the Factory keeps track of

- **Each game.** Register each repository once. A ticket in `orbit` has its own checkout and history, even if `garden` has a task with the same name.
- **Each handoff.** The coordinator carries the agreed requirements and Git revision into review and QA. A missing check or missing evidence prevents acceptance.
- **Each decision.** Answers, blockers and worker usage stay with the ticket. Connect Notion to share progress, or keep tickets local.

You control the scope and delivery instructions. If you want to inspect a change locally first, say **“Stop before merging or pushing.”** Publishing a game and spending money on media generation each require a separate decision.

## A nighttime farm in Unity

The task was to build a farm from an approved map using Unity primitives. The barn had to be visible from the gate, all four starting points had to stay clear, and players needed room to carry loot back to the wagon.

![Notion task in progress, showing the farm layout request, four starts, routes and patrol](docs/images/notion-farm.jpg)

*The original Notion card during development. The results below come from the separate local QA report.*

The programmer wrote a tool to place the farm objects but couldn't run the Editor in the worker environment. The integrator ran the tool in the ticket checkout, cleared the orchard route and adjusted the lighting. An independent QA session checked the saved scene in a clean copy of the same Git revision.

| Question | What QA observed |
|---|---|
| Could a designer still edit the level? | All 302 prefab instances retained their connections when the scene reopened. |
| Could players reach the wagon? | All four starts and three routes to the ramp were clear. Five navigation paths completed. |
| Did the scene load correctly a second time? | Two local runs loaded Main and HUD. Each had one orchard and a moving patrol, with no console errors. |

The check covered the local layout. The animals and cage were stand-ins. A four-player Steam session still needed a separate test.

<details>
<summary>Compare the view from the gate with the level layout</summary>

| From the gate | From above |
|---|---|
| [![The lit barn is visible between the gate posts](docs/images/farm-gate.png)](docs/images/farm-gate.png) | [![Overhead view of the orchard, wagon, barn and paths](docs/images/farm-overhead.png)](docs/images/farm-overhead.png) |

Open either capture at full size to inspect the scene.

</details>

## Notion tracking

Connect a board if you want the rest of your team to follow along. The active Codex chat updates the same ticket as it moves from assignment to review. If an agent needs a decision, you answer in chat and pick up where you left off. Updates wait in a queue while the chat is closed.

Working solo? Keep the tickets local. You can still review each game's history and check worker usage.

## Example prompts

Once you have the Factory installed, open it in Codex and use `$game-agent` in the main chat. Replace the sample game names with your own.

### 🌱 I have an idea

> $game-agent I want a co-op game where one player distracts a farmer while another loads apples onto a wagon. What would make the first minute fun? Give me two versions of the loop and wait for my choice before writing the GDD.

### 🍎 I already have a game

> $game-agent In Garden, two players can pick up the same apple. Fix it so only one player gets it. Once they drop it, someone else should be able to pick it up. Have a second agent review the C# and show me how QA checked both cases. Stop before merging or pushing.

### 📋 I have a plan and a Notion board

> $game-agent Use the approved farm plan and our linked board. Find the existing wagon task, list what can start now and flag anything waiting on the level layout. Give me the estimates before implementation.

### 🎬 I need a trailer

> $game-agent Plan a 15-second trailer around the moment the wagon leaves the farm. Use my gameplay clips and tell me which shots are missing. Stop at the storyboard.

## Before you buy

<details>
<summary>What does the Factory add to Codex and Unity CLI?</summary>

Unity CLI lets an agent work in the Editor. The Factory coordinates the people and tasks around that work. A programmer hands off a specific commit, a second agent reviews C# changes, and QA checks the same revision against your requirements. The ticket keeps the results together.

</details>

<details>
<summary>Can I use my existing Unity project?</summary>

Yes. Each game stays in its own Git repository. A ticket starts from a committed revision in a separate copy of your game. Commit any changes the agents need before you start.

</details>

<details>
<summary>What do I need to run it?</summary>

The documented setup uses macOS or Linux, Git, uv, Python 3.11 to 3.14 and Codex with an authenticated CLI. For Editor work, install Unity CLI and the matching Unity Editor version. You can start with a design brief before you have a Unity project.

</details>

<details>
<summary>What other costs should I expect?</summary>

You supply your own Codex access. Worker reports show known token usage and flag missing data. They exclude the main chat and don't calculate a subscription bill. Optional media services may charge separately.

</details>

## Pricing and access

This repository is a public preview. The Factory software, agent configurations and installation guide are distributed privately.

**[Ask about pricing and access on GitHub](https://github.com/AndreiDevelop/AI-Game-Factory-Unity-Showcase/issues/new?title=Pricing%20and%20access%20for%20AI%20Game%20Factory&body=I'm%20interested%20in%20AI%20Game%20Factory%20for%20Unity.%20What%20are%20the%20current%20pricing%20and%20access%20options%3F%0A%0AOptional%3A%20Unity%20version%2C%20operating%20system%20and%20team%20size.%0A%0APlease%20keep%20private%20details%20out%20of%20this%20public%20issue.)**

Include your Unity version and team size if you want help checking compatibility. GitHub issues are public. Keep email addresses, private repository links and project files out of your request.
