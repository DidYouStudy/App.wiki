# Steven's notes on working with AI agents

> **Personal and still evolving.** This is how I currently work with AI agents, and the skills that came out of it. It is not a rule for the team: take what helps, change what doesn't, and tell me what to improve.

Thank you to my teammates for your feedback. It is the reason these skills exist and are shared on the wiki, open to improvement.

## My skills

I did not have explicit skills at first. Then I realized I was repeating the same things to the agent over and over. Thanks to my teammates' feedback, I took the time to write them down as explicit files, so they can be reused and shared.

| Skill | What it helps with |
|---|---|
| [Split PR agent skill](Split-PR-Agent-Skill) | Propose, and then build, a stack of small PRs from a large change |
| [PR description agent skill](PR-description-Agent-Skill) | Clear, visual PR descriptions |
| [PR review comment agent skill](PR-review-comment-Agent-Skill) | A readable template for review comments |
| [Scrum Master agent skill](Scrum-Master-Agent-Skill) | Help the Scrum Master with task assignment, the task graph and the review groups |

They are the current, temporary result of my work with Claude. The skills and this list may keep changing.

## Why they look the way they do

- **I prefer visual things.** Large blocks of text are tedious for me to read.
- **In my experience, GPT's writing** (for example in Codex) is not as good as Claude's. It feels too mechanical and a bit unnatural to me.
- **I moved to Claude,** and its answers feel better to me: colours, diagrams, and sentences that read well. Claude is also known for being very good at visuals in front-end work and games, so maybe that is why it communicates visually well too. It may just be a personal bias.
- **I told it my preferences,** again and again: bullet points, diagrams, sections. These skills are what is left of those discussions.
- **Claude has memory,** so my preferences carry over between sessions. This may differ from other tools: I am not sure whether Copilot or the Android Studio Gemini chat have one (Antigravity does).
- So "better" here means better *for me*. Your taste may well be different.

## Models and tools matter

- **In my experience, models behave differently,** between companies (GPT, Gemini, Claude) and inside one company (Sonnet and Opus, for example). The reasoning effort changes the result too.
- **Claude is not the only good choice.** People generally say that GPT also performs very well, especially for well-defined tasks. Gemini has strong multimodal capabilities, generous usage limits, and a writing style that many find even more natural and human-friendly (from what I’ve heard, though I haven’t used it in a while). I think everyone can find the assistant that fits their needs and tastes. Personally, I prefer brainstorming with Claude, and I also use it for other things in my life, so I’ve simply stuck with it for everything.
- **Agents also felt different** in different IDEs and workspaces. At the beginning I only used the Android Studio built-in Gemini chat. I am not sure about the details, but it felt like it gave me less choice and a less convenient experience. For example, it did not offer the latest Gemini models. Antigravity is a better choice if you work with Gemini.
- **My setup:** the Claude Code desktop app, not a terminal interface. Its side panel shows not only code but also drafted messages and descriptions, and these days I give more space to the chat than to the code.
- **My rule of thumb:** Sonnet for routine or deterministic work, Opus at medium or high effort for discussions and hard problems.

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

## Still figuring out

- **Reading the code less and less.** I look at the actual code much less now. I don't know if that is a good thing. Over the next few sprints I will experiment to see what is really essential: what I should keep checking myself, and what can be left to the agent.
- **Testing.** I haven't thought much about it (unit tests, behaviors, integration tests). I will try to be more aware of what the tests actually test, because a lot of review comments are about test cases. The goal is to make that better, so we can ship faster and focus on higher-level decisions.
- **Mutation testing.** It is valuable, but I did not have the time and energy for it yet.

## What I have learned so far

- **Trying the best models at least once was worth it for me,** to see what they can do. Many problems I had were solved just by using a bigger, better model, and that saved me a lot of time.
- **Many early problems seem to have moved into the models and agents themselves.** Careful prompting, a custom harness and manual context handling were things I worried about, and the companies now handle a lot of that. When the agent felt like the bottleneck, trying another agent or model helped me more than adding workarounds.
- This is only my experience, and it may not apply to everyone.

I am still exploring. Feedback and ideas are welcome.
