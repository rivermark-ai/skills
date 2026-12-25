<p align="center">
  <a href="https://rivermark.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/rivermark-lockup-darkmode.png" />
      <img src="assets/rivermark-lockup-lightmode.png" alt="Rivermark" height="56" />
    </picture>
  </a>
</p>

<p align="center">
  The Agent Skill for <a href="https://rivermark.ai">Rivermark</a>: get designs made by an AI designer, from the AI you already use.
</p>

---

## What is Rivermark?

[Rivermark](https://rivermark.ai) is an AI designer that works on an infinite canvas. It makes ads, social posts,
carousels, slides, posters, flyers, thumbnails, logos, brand boards and motion graphics, in your brand. Everything it
makes stays editable, by you or by Rivermark.

## The skill

This repository has one skill, **`rivermark`**. It teaches your AI agent to brief Rivermark in your words, hand over your
material, check the designs that come back, and bring the finished files to you. The agent does this with the `rivermark`
CLI, published on [npm](https://www.npmjs.com/package/rivermark).

## Install

In any agent that supports skills:

```bash
npx skills add rivermark-ai/skills
```

Then ask it for a design: "Make a launch post for our new cold brew with Rivermark." The first time, it opens a page where
you approve the connection, and can create a free account.

## Claude, ChatGPT and other apps without a terminal

Connect the Rivermark MCP server instead:

```
https://app.rivermark.ai/mcp
```

## How this stays up to date

`skills/rivermark/SKILL.md` is a copy of the skill that [rivermark.ai](https://rivermark.ai) serves, and is updated from
there every day. Changes made to it here are overwritten.

## Links

- Rivermark: https://rivermark.ai
- Skills directory: https://skills.sh
