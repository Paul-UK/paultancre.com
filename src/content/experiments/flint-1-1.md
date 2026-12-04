---
title: "Flint 1.1: the blind spot moved"
finding: "In October, Flint dropped optional calendar details the user had stated, in every run, after its own reasoning had written them down. Flint 1.1 is new post-training on the same base, aimed at tool use. On the same harness it keeps the room and the reminder it used to drop, but now drops ticket labels in 10 of 10 runs, which 1.0 kept in 10 of 10, and still drops meeting attendees. On one case it keeps the attendees on early calls after the model loads and drops them once it is warm. The local 1.1 build also generates about 2.5 times slower: 48 tokens per second against 119."
track: "local-probes"
date: 2026-12-04
chart: "flint-1-1-chart.png"
chartAlt: "Two panels. Left, share of runs that did what the user asked, Flint 1.0 int4 against Flint 1.1 nvfp4. Room name on the calendar tool: 0 of 3 against 3 of 3. Reminder: 0 of 3 against 3 of 3. Calling the translate tool instead of answering: 0 of 6 against 6 of 6. Ticket labels: 10 of 10 against 0 of 10. Attendees on the standup case: 0 of 10 for both. Attendees on the retro case, 10 calls in a row: 0 of 10 against 1 of 10. The same case as the first call after unloading the model: 0 of 3 against 5 of 5. Right, generated tokens per second at 512 tokens with thinking off: 119 for 1.0 and 48 for 1.1. Reading a 42k token prompt takes 18.8 seconds against 19.3."
tools: ["flint:latest", "flint-1.1:40b-a2b-nvfp4", "Ollama 0.40.21 (MLX)"]
draft: false
---

In October I [tested Flint](/experiments/flint-benchmark/), Recursive's
mixture of experts model with 39.8 billion parameters and about 2.5 billion
active per token. It was fast and close to a dense 27B on my tool-calling
probes, with one odd blind spot. Asked to create a calendar event with
attendees, a room or a reminder, it left the detail out in every run, right
after its reasoning had named it.

Recursive has now released [Flint 1.1](https://ollama.com/library/flint-1.1).
The [model card](https://huggingface.co/RecursiveSI/flint-v1.1) says it uses
the same pretrained base with new post-training for coding, tool use and
agentic work. The headline tool claim is that unexecutable tool calls are down
to 0.4% or less. That metric would not catch what I saw. A calendar event with
no attendees is a perfectly executable call. So the question for this post is
narrow: does 1.1 still drop what you tell it?

## Setup

Same harness as October, unchanged: the 24 prompts from the August probe, the
ten harder cases, and the twelve optional field prompts plus three controls,
three runs each. Temperature 0, one model loaded at a time, one M5 Pro with
48 GB.

I reran 1.0 first on today's Ollama. Ollama uses a parser written for Flint,
and six weeks of updates could have changed what it does. They had not: 1.0
reproduced October exactly: the same three calendar misses, each a call with
only the required fields. Every 1.0 number below is from today.

Ollama reports the same architecture for the two builds, identical tensor
names, and the same Flint renderer and parser. The one difference is the
quantization. The 1.0 build is int4; the only 1.1 build that runs on MLX is
nvfp4. Keep that in mind for everything below: I can compare these two
builds, but I cannot separate the new post-training from the new
quantization.

The predictions went into the notes before any 1.1 call. The main one was
that 1.1 would keep at least 11 of the 12 optional values. It was wrong.

## The headline numbers barely move

| | Flint 1.0 | Flint 1.1 |
|---|---:|---:|
| August probe (24) | 22 | 23 |
| Harder probe (10) | 10 | 10 |
| Optional values the user gave (12) | 9 | 10 |
| Never mentioned, left empty (3) | 3 | 3 |

One point better on two rows. Underneath that, the optional field row changed
a lot more than one point.

## What changed underneath

1.1 now keeps the room name and the reminder on the calendar tool, three runs
out of three each, where 1.0 kept neither. It also fixed the other October
miss: asked to put a sentence into German, it calls the translate tool in 6
of 6 runs instead of answering in German itself.

But it picked up a miss 1.0 never had. Asked to open a ticket "and label it
frontend and auth", 1.1 creates the ticket with a title and a description and
no labels. I ran it ten times: 0 of 10 with labels. 1.0 got the labels right
10 of 10.

And the attendees are still dropped. On the standup case from the August
probe, both builds leave the two people off, 0 of 10.

The shape of the failure is exactly October's. Here is 1.1's reasoning on the
ticket, verbatim:

> Labels: frontend and auth
> Severity: not specified, so I should probably leave it out or default. The
> tool requires title and description. Labels are optional. Severity is
> optional.

Then the call, with no labels. As in October, I ran a second Ollama server in
debug mode and read the raw tokens going into the parser. The model writes
the call with two arguments, and the parser passes on what it gets. If I mark
the labels or attendees as required, both builds fill them in every time. So
1.1 can produce these values. When they are optional, it often decides not to,
against the plan it has just written down.

So the 1.1 build still has the habit. On my twelve prompts it has moved: two
values fixed, one new one dropped, one still dropped.

## The case that depends on when you ask

One case did not behave like the others. The retro prompt asks to schedule a
meeting and invite three people. In ten calls in a row, 1.1 kept the
attendees once. That one pass was the first call after the model loaded.

So I tested that directly. Unloading the model before each call, 1.1 kept the
attendees 5 of 5 times. With the model warm and a different prompt in between
each retro call, it passed once and then dropped them four times in a row.
This is at temperature 0, so in principle the same prompt should give the same
answer. Some warm state in the server is tipping a decision that sits close to
a tie. I do not know what that state is.

It is limited to that one case. The labels and the standup attendees are
dropped whether the model is fresh or warm, and 1.0 drops the retro attendees
in both states too.

It matters for testing. If you check a fix with a call or two on a freshly
loaded model, this case looks fixed. In a long agent session, where the model
stays loaded, it is not.

## Thinking off: better, not fixed

In October, 1.0 accepted Ollama's `think: false` and still reasoned, with the
reasoning hidden. Today 1.0 still reasons on a long prompt with thinking off,
but the reasoning now comes back inside the reply, ending in a stray
`</think>` tag.

1.1 has a real off switch in plain chat. The same long prompt gets a one
sentence answer in 60 tokens, with no reasoning.

With tools it is messier. On the optional field prompts with reasoning off,
7 of the 15 prompts got replies from 1.1 that contain its reasoning, ending
in `</think>`. 1.0 leaked on none of them. I checked that this is about the
tools and not the API: Ollama's native `think: false` and the OpenAI style
`reasoning_effort: none` gave identical results on both builds, with and
without tools. So neither build turns thinking off cleanly. 1.0 leaks without
tools, 1.1 leaks with them. If you parse replies in an agent, strip that tag.

## Speed: same reading, slower writing

| | Flint 1.0, int4 | Flint 1.1, nvfp4 |
|---|---:|---:|
| Reading about 2.4k tokens | 0.9 to 1.1 s | 0.8 to 1.0 s |
| Reading about 10k tokens | 3.4 s | 3.7 s |
| Reading about 42k tokens | 18.8 s | 19.3 s |
| Generating 512 tokens | 119 tokens/s | 48 tokens/s |

Prefill is unchanged. Generation is about two and a half times slower, and
for short tool calls, where most of the time goes on generating the reasoning
and the call, that is the number you feel.

I think the cause is the build, not the model. The architecture is identical.
But where the 1.0 build stores nearly everything in int4, the 1.1 build keeps
the two dense layers, part of the shared expert and the embeddings in full
BF16. Those are weights every token passes through, so each generated token
reads more memory. That is a plausible explanation, not a tested one. There
is no int4 MLX build of 1.1 to compare against, and the other 1.1 builds run
on a different runtime.

## What this does and does not show

On my Mac, the Ollama nvfp4 build of Flint 1.1 is a modest step up from 1.0
on tool calling: it fixed two dropped values and the translation miss, broke
nothing on the harder cases, and has a working thinking off switch in plain
chat. It still drops optional values the user stated, after reasoning about
them, and on a different set of fields than before. It also generates at well
under half the speed of the 1.0 build.

Because the quantization changed along with the weights, none of this is a
clean measure of Recursive's post-training. The counts are small: three runs
for most optional prompts and ten for the ones that failed. I did not test
coding ability or Recursive's own numbers, such as MCP-Atlas going from 44.2
to 66.8, and nothing here speaks to them.

The practical advice from October stands: mark the fields you care about as
required, and check the arguments that come back. With 1.1, test with the
model warm, and expect a stray `</think>` if you turn thinking off.
