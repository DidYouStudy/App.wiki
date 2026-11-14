# Steven's notes on working with AI agents
(Outdated, currently updating)

> **Personal and still evolving.** This is how I currently work with AI agents, and the skills that came out of it. Take what helps, change what doesn't, and tell me what to improve.

## My skills

I did not have explicit skills at first. Then I realized I might be repeating the same things to the agent over and over. Thanks to my teammates' feedback, I took the time to write them down as explicit files, so they can be reused and shared.

| Skill | What it helps with |
|---|---|
| [Split PR agent skill](Split-PR-Agent-Skill) | Propose, and then build, a stack of small PRs from a large change |
| [PR description agent skill](PR-description-Agent-Skill) | Clear, visual PR descriptions |
| [PR review comment agent skill](PR-review-comment-Agent-Skill) | A readable template for review comments |
| [Scrum Master agent skill](Scrum-Master-Agent-Skill) | Help the Scrum Master with task assignment, the task graph and the review groups |

## Models & Agents choice
(still draft, updating)

- **From what I heard on web and my own experience, models do behave differently ** between companies (GPT, Gemini, Claude) and inside one company (Sonnet and Opus, for example). The reasoning effort changes the result too of course. 
- **Each one have their own charateristics**. 
  - **GPT (OpenAI)**: Widely praised for excelling at well-defined backend tasks, deep scientific knowledge, and strong Computer Use capabilities on macOS. However, its prose can sometimes feel overly defensive, mechanical, and slightly unnatural.
  - **Gemini (Google)**: Stands out for its strong multimodal capabilities, generous usage limits (plus a great student discount), and a remarkably natural, human-friendly writing style—consistently ranking at the top of Text Arena. Their latest frontier lineup (Carbon, Argon, Hydrogen) has also become fiercely competitive.
  - **Claude (Anthropic):** Widely praised among developers for both back-end logic and front-end visuals. A big part of the appeal is the harness (Claude Code, especially the CLI)—it feels very mature, communicates clearly, and has powerful features like subagents and dynamic workflows (I'm still learning my way around them, though). For me personally, it's the ecosystem I enjoy working in the most.


I think everyone can find the assistant that fits their needs and tastes. 
- Personally, I prefer Claude, and I also use it for other things in my life, its answers feel better to me: colours, diagrams, and sentences that read well. I now enjoy more working within Claude ecosystem.
- **My rule of thumb:** Opus 5.5 at medium or high effort usual tasks (discussion, coding and reviewing), Sonnet 5.5 medium/high only for small fixes.

- **Agents also felt different** in different IDEs and workspaces. At the beginning I only used the Android Studio built-in Gemini chat. I am not sure about the details, but it felt like it gave me less choice and a less convenient experience. For example, it did not offer the latest Gemini models. Antigravity is a better choice if you work with Gemini.
- **My setup:** I used to work in Claude Desktop, now I'll try moving to cli to experiment agent orchestration. Also I forgot to stop GPT subscription, but anyway it turns out that it's still useful, but I would probably

## How I work

- **How much I discuss varies.** When I have time, I like to align my thinking with the model: I say what I want, discuss, and give feedback. When I run out of time, I just ask it to implement and that's it. It depends on the task and on my time.
  - In my experience, when I only said "implement", design questions (MVVM, navigation, a provider, a factory) often did not come up on their own. Discussing at the beginning helped with those.
- **I give context and try not to repeat myself.** I tell the agent to read the Scrum board, the PR and issue descriptions and the codebase itself, instead of explaining everything again.
- **I dictate when possible,** because typing is slow and inefficient. Speech-to-text, not a live voice chat. Speaking is faster than typing and reading the answer is fast, which helps most when my idea is already clear.
- **I can speak without much structure.** The model understands it and organizes it for me, so I don't have to, and that saves a lot of time.
- **I discuss first, but it is not always long.** When something is unclear, ambiguous, obscure or needs investigation, I spend more time on it. Once the initial discussion is done, I mostly let the agent go and see what it does, because it usually does well.
- **I ask more where I don't understand the mechanics.** For example Firestore's offline behavior: I keep asking until I understand what is going on.
- **I review with a more capable agent in a fresh context:** high reasoning effort, or Opus. I tried two smaller sub-agents for reviewing, and the result was not very good.

## No silver bullet

- Even with Opus, which is already very capable, I have not managed to get what I want from one chat or one sentence.
- I spent a lot of time on all this. I really like software engineering and I am passionate about it, but it was too much: around 25 to 30 hours a week. I should reduce it, because I left my other courses behind 😭.

## What I have learned so far

- **Trying the best models at least once was worth it for me,** to see what they can do. Many problems I had were solved just by using a bigger, better model, and that saved me a lot of time.
- **Many early problems seem to have moved into the models and agents themselves.** Careful prompting, a custom harness and manual context handling were things I worried about, and the companies now handle a lot of that. When the agent felt like the bottleneck, trying another agent or model helped me more than adding workarounds.
- This is only my experience, and it may not apply to everyone.

## What I will learn next

- multi-agent orchestration
- explore and use some popular (and still useful) skills
- …


I am still exploring. Feedback and ideas are welcome.
