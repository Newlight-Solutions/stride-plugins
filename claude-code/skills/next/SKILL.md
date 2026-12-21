---
name: "next"
description: "Pick up your next Stride story: the one a teammate staged for you, or the top story assigned to you, with its acceptance criteria, designs and docs. Starts it in Stride and sets up a branch."
argument-hint: "[story key, e.g. ORB-526]"
disable-model-invocation: true
---

# Pick up the next Stride story

Stride is your team's delivery record. Use its MCP tools, never a guess, for
anything about a story. Their names end in the tool name: `next_task` appears
as `stride.next_task` or `stride_next_task`, depending on your agent.

Story the user named, if any: `$ARGUMENTS`

1. **Find the story.**
   - If the user named a story (a ticket key such as `ORB-526`), call
     `get_story_context` with that key.
   - Otherwise call `next_task`. It returns the story a teammate staged for
     you with "Hand to your agent" or, when nothing is staged, the top
     unstarted story assigned to the user (the active sprint first, then by
     priority), with its full context in the same call.
   - If there is nothing to work on, say so and stop. Suggest staging a
     story from its "Hand to your agent" panel in Stride, or assigning one to
     themselves, and running `/stride:next` again.
   - If Stride's tools are missing, or answer that the request is not
     authorized, the user needs to sign in to Stride. Ask them to run `/mcp` in Claude Code, select the Stride server (`plugin:stride:stride`), and choose Authenticate (Re-authenticate if it was signed in before), which opens a browser window to sign in to Stride; in the Claude app, open Customize → Connectors and connect Stride instead.
2. **Stop if the story is held for a decision.** A story labelled
   `needs-decision` came from a document that contradicts itself or states
   nothing testable for part of it. Do not build it and do not pick an answer
   yourself: show the user the open questions at the end of its description,
   and stop until they are answered in Stride (a person removes the label
   when it is settled).
3. **Read the source first.** A story made from an uploaded or pasted
   document carries `sourceDocument`: the text it was written from. Read it
   before the criteria. The source outranks a criterion: where a criterion
   disagrees with it, leaves one of its rules out, or two criteria cannot
   both be true, say exactly which, and ask the user before you build that
   part. Copy the source's values (numbers, names, messages, file names,
   codes) character for character. If `sourceDocument` says it is only part
   of the document and the part you need is missing, call
   `get_story_context` again with `sourceFull: true`.
4. **Brief the user** in a few lines: the key and title, the goal in a
   sentence or two, every acceptance criterion as a numbered list, any
   disagreement with the source you found, and whatever is linked that
   changes the work (designs, documents, open defects, and the stories this
   one depends on: their criteria come with the story, so you do not need to
   open them). Keep this list of criteria: `/stride:done` compares it with
   the story as it stands then.
5. **Start it in Stride.** If the story is still to do, call
   `update_story_status` with the key, status `IN_PROGRESS`, and a one-line
   comment that you have picked it up. Leave a story that is already in
   progress or further along where it is. If Stride reports a conflict
   because a person edited the story, read it again with `get_story` and
   retry once. Never pass `force` unless the user explicitly tells you to
   overwrite their teammate's edit.
6. **Set up the work.** In a git repository, create and switch to a branch
   named after the key and title, such as `orb-526-export-csv`, unless the
   user is already on a branch for this story. Never discard, reset or stash
   uncommitted work without asking.
7. **Implement it** against the source and the acceptance criteria, keeping
   the user in the loop. Never change a quality gate's rules, and never
   record a test result you did not get from running the test, to make a
   check pass. When it is done, suggest `/stride:done` to check the work and hand
   it back for review.
