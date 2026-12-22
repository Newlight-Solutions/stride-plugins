---
name: "done"
description: "Finish the Stride story you are working on: check it against its acceptance criteria, record what changed, and move it to In Review."
argument-hint: "[story key]"
disable-model-invocation: true
---

# Finish the current Stride story

Stride is your team's delivery record. Use its MCP tools to read and update
the story. Their names end in the tool name: `update_story_status` appears as
`stride.update_story_status` or `stride_update_story_status`, depending on
your agent.

Story the user named, if any: `$ARGUMENTS`

1. **Find the story or stories**: the keys the user named; else what you
   picked up in this conversation; else the key in the current git branch
   name (`orb-526-export-csv` is `ORB-526`); else ask. If you briefed it in
   this conversation, use that brief and its `specVersion`: do not read the
   story again. Otherwise read it once with `get_story_context`, passing
   `include` as `["acceptance_criteria", "tests"]` (and the others in
   `moreStoryIds`). If Stride's tools are missing or not authorized, ask the
   user to run `/mcp` in Claude Code, select the Stride server (`plugin:stride-delivery:stride`), and choose Authenticate (Re-authenticate if it was signed in before), which opens a browser window to sign in to Stride; in the Claude app, open Customize → Connectors and connect Stride instead.
2. **Check the work, once.** Run the repository's own tests and linters for
   the code you changed. If anything fails, report it and stop, unless the
   user tells you to go on.
3. **Check every acceptance criterion** against the change, and list each as
   met, or not met with the reason.
   - With a `sourceDocument`, check each rule it states for the story as
     well, `documentRules` included, and its exact values (numbers, names,
     messages, file names, codes). A rule of the source the change does not
     meet is not met, whatever the criteria say.
   - A story labelled `needs-decision` was never settled: say so, and do
     not hand it over as finished.
4. **Commit, if the user wants it.** If the changes are not committed, ask
   whether to commit them; if yes, commit on the story's branch with a
   message that starts with the key (`ORB-526: ...`). Push and open a pull
   request only when the user asks. When GitHub is connected to Stride, a
   branch or pull request whose name contains the key links to the story.
5. **Record it in Stride, in one call.**
   - Everything met: `update_story_status` with the key, status `IN_REVIEW`,
     the `specVersion` you hold, and a comment that says what changed, which
     tests you ran, and the pull request URL if there is one. For a set, the
     other stories go in `more`, each with its own `specVersion` and comment.
     A person marks it Done after review; do not move it to Done unless the
     user asks, and if Stride refuses the move, leave it in review.
   - If Stride answers that the story changed since you read it, nothing
     was written: it returns what changed. Tell the user, check the work
     against the story as it stands, and call again with the `specVersion`
     it returned once that is met.
   - Some not met: leave the status as it is, add a comment with
     `create_comment` (entity type `story`) saying what is done and what
     remains, and ask the user how to go on.
   - Record only test results you got from running the tests. They count
     toward a quality gate after a person confirms them in Stride: say so.
     Never change a gate, a test or a result to make a gate pass; if a gate
     fails or is waiting for a person, report what it measured.
   On a conflict because a person edited the story, read it again with
   `get_story` and retry once. Never pass `force` without the user's
   explicit approval.
6. **Tell the user where each story stands**, with its key. To pick up the
   next one, they can run `/stride-delivery:next`.
