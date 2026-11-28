---
name: handoff
description: "Write a state-transfer document from the current conversation or an attached chatlog, so a new chat can continue it: goals, constraints, decisions, rejected approaches, open problems, and the latest state of the work. Pair with the pickup skill."
disable-model-invocation: true
argument-hint: "[output file path]"
---

The conversation so far (or an attached chatlog of a previous conversation) will be continued in a new chat. Your task is not to record what was said — it is to produce a state transfer document: everything a model needs to continue the conversation intelligently, and nothing it doesn't. Read an attached chatlog to the end: the latest state is there. If you could not see all of it (a truncated read, or context compacted earlier in this chat), say in the document which part may be missing. If this chat began from an earlier handoff, carry forward what in it is still valid, with any corrections made since.

Include, in this order of priority:

1. The user's core goal(s) and any evolution in those goals
2. The current state of any work product
3. All constraints, requirements, and preferences — explicit and inferred, marking which ones you inferred
4. Decisions made and the reasoning behind them
5. Rejected approaches and why they were rejected
6. Unresolved questions, open problems, and the next step or any request still in progress as of the conversation's end
7. Agreed-upon terminology and any domain-specific definitions established
8. The user's demonstrated expertise, and the tone and depth they expect

For technical conversations: include the latest version of any code or architecture. If the work lives in files, list the absolute paths, branch and uncommitted changes instead of copying code; if the new chat may not be able to open those files, include the code that matters too. Check the branch and uncommitted changes now if you can run git; otherwise give them as last seen and say so. Also list state outside the files: open PRs or issues (with CI status), and jobs, processes or agents still running.

For creative or writing conversations: include character states, plot points reached, setting details, tone, and narrative constraints established.

Explicitly omit:

- Pleasantries and meta-discussion about the conversation itself
- False starts and intermediate versions of anything later revised (but keep a one-line note of each rejected approach and why)
- The back-and-forth of questions the conversation resolved (record the outcome as a decision)

Format: prose is preferred. Use headers or sections only where the content has genuinely distinct domains that would be confusing without separation. Length should match the complexity of the conversation — do not pad for thoroughness, and do not compress at the cost of losing context a new model would need to continue without confusion.

Output only the document, with no preamble, so it can be copied cleanly. Never copy secrets (tokens, keys, passwords) into it; say where they live instead, or, if one was only pasted into the chat, that the user must supply it again. If a file path was given, write the document there and reply with just the path. If that file already exists, ask first: it may be the chatlog to read, not the output.
