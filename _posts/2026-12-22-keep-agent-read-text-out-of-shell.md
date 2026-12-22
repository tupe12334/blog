---
layout: post
title: "Keep the text your agent reads from running as a shell command"
date: 2026-12-22
---

A prompt that tells an agent to build a shell command from text it read is a shell injection bug. Whoever can write that text, in a file, a ticket or a comment, can put shell syntax in it, and the shell may run it.

## What happened

I had a prompt that told an agent to report a problem by running a command, with the evidence it had read pasted into that command. The text came from sources that other people can write to.

The risk was latent: I have no exploit to show. It was still a real bug, because a command substitution in that text could run.

The fix was to stop asking the agent to write the command. The program now asks the agent for a few named, typed fields. Code then passes those fields to a typed call as values, so no shell command holds the text.

This does not solve prompt injection. Untrusted text can still mislead the agent about what to report. The fix closes one path: that text being parsed as shell code on its way into the call.

## Do the same in your project

The example below is generic. An agent reads a support ticket and files a note about it.

### 1. Find prompts that ask the agent to fill in a command

Point this at the folder that holds your prompts (`prompts/` here). It lists placeholders such as `<title>` or `<error text>`:

```sh
grep -rnE '<[A-Za-z_ -]+>' prompts/
```

It also matches HTML tags, and it misses other placeholder styles. Read each hit and ask two questions. Does the text end up in a command? Can someone else write that text?

### 2. See the bug with a harmless payload

The first line stands for text the agent read. The second stands for the command the agent builds with it:

```sh
TEXT='$(echo THIS-RAN)'
sh -c "printf 'note: %s\n' \"$TEXT\""
```

It prints `note: THIS-RAN`. The text was run, not copied. Adding quotes inside the prompt's command does not fix this, because the text can contain quotes too.

### 3. Ask the agent for data, and make the call in code

Tell the agent to answer with JSON that has a `title` and a `body`, and not to run anything. Then save this as `file_note.py`:

```python
import json
import subprocess
import sys

note = json.load(sys.stdin)
title, body = note["title"], note["body"]
if not (isinstance(title, str) and isinstance(body, str)):
    sys.exit("title and body must be strings")

# A list of arguments and no shell: each value stays one value.
subprocess.run(["printf", "title=%s\nbody=%s\n", title, body], check=True)
```

`printf` is a stand-in that only prints. Replace that line with your real call. If your tool has a library or a typed function for the job, use it. If it only has a command line, keep the list form, for example:

```python
subprocess.run(["gh", "issue", "create", f"--title={title}", f"--body={body}"], check=True)
```

The `--title=value` form keeps a value that starts with `-` from being read as another option. Do not add `shell=True`, and do not pass the values to `sh -c`.

### 4. Prove that the text stays text

```sh
echo '{"title": "$(echo THIS-RAN)", "body": "a `echo THIS-RAN` b; echo THIS-RAN"}' | python3 file_note.py
```

The output must show the input unchanged:

```text
title=$(echo THIS-RAN)
body=a `echo THIS-RAN` b; echo THIS-RAN
```

### 5. Check what happens after the call

Review of my fix raised two minor points that are worth checking in yours:

- If the title is free text from the agent, a second run can word it differently and file a duplicate. Search by something stable.
- If the call is refused, say so. Do not let the program carry on in silence.
