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

1. **Find the work, in one call.**
   - One story the user named (a key such as `ORB-526`): `get_story_context`
     with that key.
   - Several stories or an epic the user named: `get_story_context` with the
     first key and the others in `moreStoryIds` (up to 11; for an epic, list
     its stories with `list_stories` first). They come back together, with
     the text they share sent once. Build them in one pass (steps 3 to 6 for
     the set), not one story at a time.
   - Nothing named: `next_task`. It returns the story a teammate staged for
     you or, failing that, the top unstarted story assigned to the user.
   - Nothing to work on: say so and stop. Suggest staging a story from its
     "Hand to your agent" panel, or assigning one, and `/stride-delivery:next` again.
   - Stride's tools missing or not authorized: ask the user to run `/mcp` in Claude Code, select the Stride server (`plugin:stride-delivery:stride`), and choose Authenticate (Re-authenticate if it was signed in before), which opens a browser window to sign in to Stride; in the Claude app, open Customize → Connectors and connect Stride instead.
2. **Stop at a story held for a decision.** A story labelled
   `needs-decision` came from a document that contradicts itself or states
   nothing testable for part of it. Do not build it and do not pick an
   answer: show the user the open questions at the end of its description.
   In a set, leave it out and build the rest.
3. **Read the source first.** A story made from a document carries
   `sourceDocument`: the text it was written from. It outranks a criterion.
   Where a criterion disagrees with it, leaves one of its rules out
   (`documentRules` apply to every story), or two criteria cannot both be
   true, say exactly which and ask before you build that part. Copy the
   source's values (numbers, names, messages, file names, codes) character
   for character. If it says it is only part of the document and the part
   you need is missing, call `get_story_context` with `sourceFull: true`.
4. **Brief the user** in a few lines per story: key and title, the goal,
   every acceptance criterion numbered, any disagreement with the source,
   and what is linked that changes the work (designs, documents, open
   defects, decisions; the criteria of stories it depends on come with it).
   Keep each story's `specVersion`: `/stride-delivery:done` hands it back with it.
5. **Start it in Stride.** For a story still to do, call
   `update_story_status` with the key and status `IN_PROGRESS` (for a set:
   the first key, and the others in `more`). Leave a story that is further
   along where it is. On a conflict because a person edited the story, read
   it again with `get_story` and retry once. Never pass `force` unless the
   user explicitly tells you to overwrite their teammate's edit.
6. **Build it.** In a git repository, work on a branch named after the key
   and title (`orb-526-export-csv`; one branch for a set), unless the user
   is already on one. Never discard, reset or stash uncommitted work without
   asking. Implement against the source and the criteria, keeping the user
   in the loop. Run the tests and linters once, when the work is complete,
   not after every story.
7. **Never make a check pass by changing what it measures.** Do not change a
   quality gate, delete or rewrite a test, or record a result you did not
   get from running the test. A result you record counts toward a gate only
   after a person confirms it in Stride: say that, and do not open a new run
   to get around a failing one. When the work is done, suggest `/stride-delivery:done`.
