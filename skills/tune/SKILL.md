---
name: tune
description: Infer refinements to something under development (a skill, agent, prompt or spec) from how the user changed its output. Use when the user says "tune" or asks what their corrections say about the thing that produced the output.
disable-model-invocation: true
---

Subject: the given skill, agent, prompt or spec; otherwise whatever produced output in this conversation.
Evidence: the output and the user's response to it.
Source: the given file; otherwise the conversation log (Claude Code: JSONL at `~/.claude/projects/<project>/<session-id>.jsonl`). Where output has versions (files, artifacts), diff them.

Each correction is a symptom. Infer the rule, then its cause or gap in the subject.
Prefer, in order: cut, replace, refine. Add only if none fixes it.
Group corrections that share a rule.
Skip one-off taste and facts the subject couldn't have known.
A rule already held only in memory belongs in the subject.

Respond in BLUF format.
Per refinement: the rule, the evidence (before → after), the edit to the subject in the subject's own style.
Flag corrections that contradict each other or the subject.
For decisions use SBAR, with a recommendation.
Don't name BLUF or SBAR, or their parts.
Ask before editing the subject.
