---
name: lecture-transcript
description: "Clean up and structure academic lecture transcripts. Fixes speech-to-text errors, adds headings, and creates study summaries. Use for any transcript, recording, or lecture notes — 'fix transcript', 'summarize lecture', 'clean up notes'."
---

# Lecture Transcript Processor

Process raw academic lecture transcripts (typically from speech-to-text) into clean, structured documents useful for studying.

## Step 1: Read and Analyze

Read the entire transcript first. Note:

- **Speakers:** Who is speaking? Look for name mentions, role descriptions, speaker transitions.
- **Topic structure:** Main topics, subtopics, and natural transitions.
- **Unclear passages:** Garbled names, incoherent sentences, ambiguous terms — collect for clarification.
- **Language:** Output in the transcript's language. If mixed or unclear, ask the user.

## Step 2: Clarify and Confirm

Ask the user about passages you couldn't confidently interpret, especially:

- **Proper names** (people, institutions, methods, theories) — provide surrounding context.
- **Technical terms** mangled beyond recognition.
- **Structurally broken sentences** with multiple possible meanings.

Don't ask about things you can confidently fix (obvious typos, missing punctuation, clearly misheard common words).

Also ask:
- Where to save output, if not specified.
- Whether they want the corrected transcript, a summary, or both. Default to both if context suggests exam prep.

**Respect the user's request.** If they ask only for a transcript, produce only that. If only a summary, only that. Produce both only when explicitly asked or clearly implied (e.g., "process this for exam prep").

## Step 3: Corrected Transcript

### Fix

- **Speech-to-text errors:** Garbled words, phonetic misspellings. Use context to infer correct words.
- **Filler and artifacts:** Remove fillers ("nou," "zeg maar"), false starts, repetitions, self-corrections — only when they add no meaning.
- **Run-on passages:** Break into proper sentences and paragraphs. Add punctuation.
- **Crosstalk:** Clean overlapping speech into coherent exchanges.

### Preserve

- **All substantive content.** Never silently remove information, examples, or nuances. When in doubt, keep it.
- **Speaker voice.** Keep characteristic phrasing that carries meaning — don't rewrite into essay prose.
- **Q&A exchanges.** Mark them clearly.
- **Examples and anecdotes.** Pedagogically valuable; keep intact.

### Structure

Use markdown with clear heading hierarchy:

```
# Title: [Lecture topic / Course name — Session number]

**Metadata block** (course, date, speakers — whatever is available)

## Major section headings (topic boundaries, speaker changes)

### Subsection headings (subtopics within a section)

**Bold labels** for Q&A ("Vraag uit de groep:", "Antwoord:")
```

- Headings should describe content, not generic labels. "Retrieval Practice (jezelf toetsen)" > "Effectieve strategie 1."
- Use bullet points only for actual lists. Running text stays as prose.
- Do not use horizontal rules (`---`).

## Step 4: Study Summary (if requested)

A separate, self-contained document optimized for exam review. A student should be able to study from just the summary.

### Principles

- **Organized by concept, not lecture chronology.** Group related ideas; reorganize if the lecturer jumped between topics.
- **Include concrete examples and research findings.** Brief but specific — these are memorable and exam-relevant.
- **Essential over illustrative.** Cover all testable concepts; trim engagement-only anecdotes.
- **Use lecture terminology.** Students will be tested on these terms.

### Structure

```
# Samenvatting [Topic] — [Session identifier]

## [Major concept 1]
Explanation in prose. Key definitions, mechanisms, distinctions.

## [Major concept 2]
...
```

One concept per section. Bold key terms on first use. No horizontal rules (`---`).

## Step 5: Proofread

Reread output carefully before saving. Watch for:

- **Spelling errors in the target language.** For Dutch: "d"/"t" endings, carried-over garbled fragments.
- **Names and technical terms.** Check against the original and user clarifications.
- **Consistency.** Same term spelled the same way throughout.

## Step 6: Save and Deliver

Save to the user-specified location (or workspace folder if unspecified) with descriptive filenames. Present files with computer:// links and a brief note about contents. Only produce requested files.
