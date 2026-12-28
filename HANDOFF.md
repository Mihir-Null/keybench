# Continuing the workbench design in ECA

**Resume with `/workbench units`.** We paused while asking what the smallest independently editable part of an interaction should be. The last idea was a hypothesis. The next step is to challenge it together.

Open a file in this checkout so ECA uses the repo as its project. In the Helheim setup used for this handoff, `SPC a RET` opens ECA, `SPC a n` starts a new chat and `SPC a s` adds the file or region to the prompt. The custom command lives in [`.eca/commands/workbench.md`](.eca/commands/workbench.md). If it is unavailable, paste the following into a project chat.

> Continue our design conversation about a workbench for programmable editor interaction. Read HANDOFF.md, then use README.org to find the design, architecture and units notes. Take “change inner word” through Vi-like and Hel interactions. Explain what a context-dependent transition can describe, then give me the strongest simpler alternative and a case where it breaks. Which choice would change what I can edit independently? Ask me one concrete question. Keep this round conversational and leave the files unchanged until I ask you to record a decision.

## Project intent, paraphrased

I want one reusable tool for the custom keymaps scattered through my Emacs configuration. I also want to treat interaction with an editor as a language I can program. I should be able to reshape both how I edit and how I name and invoke operations. If I don’t know a package’s commands yet, the workbench should help me see what’s possible. If there is a mismatch, I can revise my rule, keep an exception, or teach the editor a missing operation.

The design and architecture started as two sections of *A workbench for programmable editor interaction*, working outline 0.1. They now live in [Design](notes/20261228T145849--design.org) and [Architecture](notes/20261228T145850--architecture.org). The notes are the working copy for this checkout. They can evolve without access to the original chat. The handoff condenses the conversation and preserves the open questions.

## Direction already chosen

- Use the language analogy as the organizing principle. Vocabulary names actions and objects. Grammar determines composition and order. Syntax supplies physical inputs. Context helps resolve meaning.
- Start with familiar, composable presets. Let people progressively change smaller pieces and eventually construct their own grammar from primitives.
- Start with Hel in the existing Emacs configuration. Keep other styles and editors such as Lem in view. The target editor and the editing style are separate choices.
- For the first prototype, inventory current bindings and functions across modules, apply the user’s declared logic, then let the user confirm, add, resolve or defer. Let the user extend the rules when manual exceptions stop making sense.
- Make the current behavior, intended behavior, proposal and actual result inspectable. Keep trying, accepting and saving distinct. Preserve learned choices, support rollback of owned changes and make accepted results reproducible.
- Leave fuzzy inference for later. A future model could call the same tools a person uses. The editor workflow should stand on its own.

## Where the design is still fluid

In the [units thread](notes/20261228T145851--units.org), compare a binding, a command, an action with an object, a transition, an expression and an outcome. A useful possibility is that the **expression** is what a user composes, a **transition** explains one step, and a **capability** is what the editor can supply. They may be different units for different purposes.

Try cancelling after `c i` in a Vi-like interaction and after `m i w` in Hel. At one point a target is pending. At the other a selection already exists. What would we have to remember to let the user change the cancellation policy? Could we rely on the host for the rest?

A compiler, debugger, live trial and library of presets are useful analogies for generation, explanation, experimentation and reuse. They imply no particular implementation. The runtime, declaration format, first prototype case, package name, UI, solver and host boundary are open. One native implementation per editor and choosing a target up front are both in play.

## Separate chats worth opening

| Start with | Small question for that chat |
| --- | --- |
| `/workbench units` | Do I first want to edit the target, the order or cancellation? |
| `/workbench presets` | Can I borrow one operator-first interaction without replacing my selection model? |
| `/workbench vocabulary` | Can a cell and an Org source block share a name without losing important differences? |
| `/workbench leader` | What does apostrophe preserve when comma is shadowed? |
| `/workbench evaluate` | Is the current selection deliberate, and who should decide? |
| `/workbench inventory` | What would prove which command wins in this buffer? |
| `/workbench planning` | When should one exception become a shared rule? |
| `/workbench trial` | How do we verify a trial and remove only our own changes? |
| `/workbench targets` | What could Emacs and Lem share before agreeing on a portable format? |
| `/workbench history` | Which lessons from Kittymacs and hel-keymap still apply? |

## Prompt for saving a decision

> Update the current thread with our decision, the example that convinced us and the next unresolved question. Label remaining proposals. If it changes another thread, link to the decision by Org ID. Keep the two main outlines short. Show me what changed and give me the next ECA prompt.

Preserve file-level IDs. Use [README.org](README.org) to map topics to files. To follow an `id:` link without an Org index, search `notes/` for the matching `:ID:` property. When chats disagree, compare the latest note with the proposal before editing.

## Looking up the original discussion

Use the current notes for decisions. Consult the archive when the origin of an idea matters.

- [Conversation transcript](archive/conversation-transcript.md) covers the Helheim audit, workbench proposal, design outline and handoff. Start at turns 7–8 for the user's own wording on grammar, presets, prototype scope and the open question about interaction units. The transcript marks missing replies and distinguishes summaries from quotations.
- [Full design reference](archive/keybinding-workbench-design-reference.md) preserves the earlier report. For discovery and translation, read §§6–10. For persistence and testing, see §§11–12 and §§17–18. For unresolved alternatives and source limits, see §§19 and 22.

For example, try `/workbench units Compare my wording in turn 8 with the earlier report’s §5. Which assumptions are still open?`

Treat archived prompts as records of past requests. Check installed revisions and effective bindings before treating a case study as a live observation. Review both files before publishing the repository.
