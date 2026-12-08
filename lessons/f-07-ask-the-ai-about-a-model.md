---
id: F-07
title: Ask the AI about a model
summary: Connect your own AI assistant to EA Explorer, ask it about the Protea model in plain words, and check its answers against the model.
---

## What you will do

Connect your own AI assistant (Claude, or another that supports MCP) to EA Explorer, ask it four questions about your
Protea model in plain words, and check every answer against the model. The AI works with your rights: it reads what
you can read, and you decide what to trust.

## Before you start

- The model **Protea Insurance (tutorials)** (F-03), and F-04 done: you will check the AI's answers yourself.
- An AI assistant that can use MCP connectors, such as Claude Desktop or Claude Code, on your computer.
- The starting file **f-07-questions.xlsx**; the answers are in **f-07-answers.xlsx**.

## Steps

1. In EA Explorer, press **/** and type **connect your ai**. Open **AI (MCP) > Connect your AI assistant**. It shows
   EA Explorer's address for AI assistants and how to add it to yours.
2. Follow what the screen says for your assistant. On a server with a public address, add it as a connector and sign
   in when your browser asks. Otherwise make a token with the **MCP** area, read only, and add it as the screen shows.
3. In your AI assistant, ask something simple first: *List the models I can see.* **Protea Insurance (tutorials)** is
   in the answer.
4. In EA Explorer, open **AI (MCP) > My AI activity**. The call your assistant made is there: every question it asks
   EA Explorer is recorded.
5. Ask the four questions in **f-07-questions.xlsx**, one at a time, naming the model each time, for example: *In the
   Protea Insurance (tutorials) model, which applications does the Head of Finance IT own?* Write each answer down.
6. For each answer, ask the assistant which entities it used. Open one or two of them in EA Explorer and check.
7. The last question, which entities have no relationships, is a hard one for an AI: it has to look at everything.
   Compare its answer with what you find yourself, and note where it was right, wrong or incomplete.

## Check your work

Compare with **f-07-answers.xlsx**. An AI answer is a lead, not a fact: the model is the fact. Where the AI and the
model differ, the model wins, and the entities the AI names tell you where to look.

## If something goes wrong

- **The assistant cannot connect.** Check the address, and that the token has the **MCP** area. In PowerShell, not
  cmd, when you paste a token into a command.
- **The assistant says it cannot see the model.** It sees only what you can see: check your roles on the model.

## What next

You have finished Foundation. Choose a path for your role on the Tutorials page. To read more:
[[connect-your-ai-assistant]], [[explore-a-model-with-ai]].
