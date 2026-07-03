---
name: human-writing-authenticity
description: Rewrites AI-assisted drafts into natural, voice-driven writing by increasing sentence variation, specificity, and stylistic asymmetry while removing common AI phrasing patterns. Use when polishing blog posts, technical docs, or professional writing that should read more human in contexts where AI assistance is allowed.
disable-model-invocation: true
---

# Human Writing Authenticity

Use this skill to revise draft text so it sounds less templated and more naturally authored.

## Non-negotiable guardrails

Apply this skill only in allowed contexts (for example: editing your own drafts, brainstorming, or AI-assisted writing where disclosure/policy allows it).

Do **not** use this skill for:
- Academic cheating
- Certification/exam fraud
- Undisclosed journalism or scientific ghostwriting
- Any environment that explicitly prohibits AI assistance

## Rewrite workflow

Copy this checklist and mark progress:

```text
Revision Progress
- [ ] 1) Delete high-signal AI openers/closers
- [ ] 2) Replace generic wording with concrete specifics
- [ ] 3) Increase burstiness (short/long sentence alternation)
- [ ] 4) Add authentic voice markers
- [ ] 5) Run final audit
```

### 1) Delete high-signal AI patterns

Remove (usually without replacement):
- "In today's [x] landscape"
- "It is important to note"
- "At the end of the day"
- "In conclusion"
- "Moving forward"
- "The key takeaway is"

Avoid structural fingerprints:
- Hedge openers ("In a world where...")
- Tricolon lists (three-item parallel lists by default)
- Em-dash bridge overuse
- Over-neat resolution closers

### 2) Replace abstractions with specifics

Prefer concrete nouns, names, metrics, dates, and tools.

Examples:
- "cloud platform" -> "EC2", "Vercel", "Cloud Run"
- "device" -> "MacBook Pro"
- "studies show" -> name study/source or remove claim

Replace common AI-heavy wording:
- leverage/utilize/facilitate -> use/help/enable
- robust/holistic/seamless -> strong/complete/smooth
- transformative/paradigm/framework -> major/model/system (or specific term)

### 3) Increase burstiness and surprise

Target rhythm:
- 20% fragments (1-5 words)
- 30% short sentences (6-12 words)
- 30% medium sentences (13-22 words)
- 20% long sentences (23-45+ words)

Tactics:
- Alternate sentence sizes aggressively (short -> long -> short)
- Use occasional fragments for emphasis
- Break perfect parallel structure
- Prefer contractions where tone allows ("it's", "don't", "can't")
- Use vivid verbs and sensory detail instead of neutral generic verbs

### 4) Add authentic voice markers

Use lightly and naturally:
- Personal anchors: "In my experience...", "Last time I tried this..."
- Uncertainty where honest: "I could be wrong, but..."
- Meta-comments: "Quick tangent." / "Anyway."
- Emotional texture when appropriate: frustration, surprise, skepticism

### 5) Final audit before delivery

Run this quick pass:
1. Any sentence that fits almost any topic? Add specifics.
2. Any repeated corporate filler words? Replace or delete.
3. Too many same-length sentences in a row? Reshape rhythm.
4. Too polished or symmetrical? Introduce natural asymmetry.
5. Ending too neat? Close on a concrete fact, tension, or open question.

## Output format

When rewriting for a user, return:
1. **Rewritten draft**
2. **Change notes** (3-7 bullets describing what was changed: wording, rhythm, structure, voice)

Keep meaning intact unless the user explicitly asks for content changes.
