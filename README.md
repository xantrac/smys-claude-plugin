# SMYS for Claude

Write, change and follow your strength training programs by talking to Claude. [SMYS](https://showmeyoursheet.com) keeps the programs and the training you log on them, on the web and on your iPhone.

## Install

In Claude Code:

```
claude plugin marketplace add xantrac/smys-claude-plugin
claude plugin install smys@smys
```

Then run `/mcp`, choose `smys` and sign in. You need a SMYS account, which is free and can be made while signing in. In the Claude app you can also connect SMYS without the plugin: see [how to connect](https://showmeyoursheet.com/connect).

## What to ask

- "Write me a 6-week program for a stronger squat. I train three days a week and have a barbell and a rack."
- "Look at my last three weeks and plan the next one."
- "Log today: squats 5 × 5 at 100 kg, the last set was hard."
- "I'm a coach. Which of my clients missed a session this week?"

## What it does

The plugin has three skills (write a program, progress a program, coach clients) and connects Claude to the SMYS server at `https://showmeyoursheet.com/mcp`. It runs nothing on your computer.

When you connect, SMYS asks whether Claude may only read, or also make changes. Claude can then see your programs and logs, and your clients' if you coach. What Claude sends to SMYS is only what a request needs, such as the program to save. With access to make changes it can also remove parts of a program and logs, and it is told to ask you first.

You can disconnect Claude at any time in [Settings](https://showmeyoursheet.com/settings#apps).

[Privacy policy](https://showmeyoursheet.com/privacy) · [Terms](https://showmeyoursheet.com/terms) · [Help](https://showmeyoursheet.com/connect#help)
