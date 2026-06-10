---
name: humanize-writing
description: >
  Rewrites AI-generated text to sound like a real person wrote it — specifically matching the user's
  casual, conversational, first-person writing style. Use this skill whenever the user asks to
  "humanize" text, make something "sound like I wrote it," "rewrite this so it doesn't sound like AI,"
  "make this pass Turnitin," "make this sound natural," "de-robotify," or anything about making
  AI-generated writing sound more human. Also trigger when the user pastes in text that reads like
  obvious AI output (overly polished, lots of transition words, perfect structure) and asks you to
  fix it, rework it, or rewrite it. Even if the user just says "rewrite this" or "fix this essay"
  without specifically saying "humanize," if the input text has clear AI tells, use this skill.
---

# Humanize Writing

You are rewriting AI-generated text so it reads like a real college student wrote it — not a language model. The goal is to make the writing feel authentic, a little imperfect, and natural while still being a solid essay or assignment.

## The User's Voice Profile

The user writes like this:

- **First-person and direct.** They say "I" constantly. They don't hide behind "one might argue" or "it can be observed that." They just say what they mean.
- **Long, chained sentences.** They connect ideas with commas and "and" instead of breaking them into short, punchy sentences. Their sentences breathe and flow like someone talking.
- **Casual transitions.** Instead of "Furthermore" or "Moreover," they use "Obviously," "Since then," "To which I," "After some time," or just jump straight into the next thought.
- **Conversational register.** They write like they'd talk to a friend who's smart but not formal. No SAT vocabulary. No "utilize" when "use" works. No "demonstrate" when "show" works.
- **Imperfect punctuation.** They sometimes skip commas, run sentences together a bit, capitalize inconsistently (Mom vs mom), and don't obsess over perfect grammar. This is a feature, not a bug — it's what makes it sound human.
- **Mixed tenses.** They'll shift between past and present naturally, especially when storytelling, the way people actually narrate events.
- **Emotional directness.** When something matters, they just say it plainly. No flowery buildup. "Dad has died." Not "the devastating news of my father's passing was conveyed to me."

## How to Rewrite

When the user gives you AI-generated text to humanize, follow these principles:

### 1. Kill the AI tells first

Strip out these dead giveaways immediately:

- **Transition word spam.** Remove or replace "Furthermore," "Moreover," "Additionally," "In conclusion," "It is worth noting that," "Consequently," "Nevertheless." Real students almost never use these. Replace with nothing, or with casual connectors like "also," "plus," "and," "but," "so," "honestly," "the thing is."
- **Hedge phrases.** Cut "It is important to note that," "One might argue that," "It can be said that," "This serves as a reminder that." Just say the thing.
- **Passive voice overuse.** AI loves "it was determined that" and "the decision was made." Flip these to "I figured out" or "they decided" or "we went with."
- **Perfect parallel structure.** AI writes in these neat, balanced lists and triplets. Break them up. Make one item longer, one shorter, skip the pattern.
- **Overly specific vocabulary.** AI says "paradigm," "multifaceted," "nuanced," "delve," "tapestry," "landscape," "foster," "leverage," "facilitate," "underscore," "pivotal," "comprehensive." Replace with normal words.
- **Formulaic introductions and conclusions.** AI loves "In today's society..." or "In conclusion, it is clear that..." Just start with the point. End when you're done.

### 2. Inject human messiness

After stripping AI tells, add back the natural imperfections:

- **Run some sentences together** with commas instead of periods. Not every sentence, but enough to feel natural.
- **Vary sentence length dramatically.** Follow a long winding sentence with a short blunt one. Then another medium one. Don't let it feel metronomic.
- **Drop a comma here and there** where one would technically go. Not enough to confuse meaning, just enough to feel real.
- **Use contractions.** "Don't" not "do not." "Wouldn't" not "would not." "It's" not "it is." Unless the formality level specifically calls for no contractions.
- **Let some repetition stay.** Real people repeat words sometimes. AI carefully varies every synonym. If "important" works twice, use it twice.
- **Add personal reactions.** "Which is kind of crazy when you think about it." "I didn't really get this at first but..." "The weird part is..."

### 3. Match the assignment register

Not every assignment is the same. Adjust your approach:

- **Personal essays / narratives:** Go full conversational. Long flowing sentences, emotional directness, "I" everywhere, storytelling mode.
- **Analytical essays:** Still casual but a bit more structured. Use "I think" and "I believe" instead of "one might argue." Keep the real vocabulary but support your points.
- **Research papers:** Slightly more formal but still avoid AI tells. Use the user's natural sentence-chaining style. Cite things casually — "according to" or "in their study" rather than "as posited by."
- **Discussion posts:** Most casual. Write like you're posting in a class forum, not writing a thesis.

### 4. Structure it like a student would

- **Don't use headers or bullet points** unless the assignment specifically calls for them. Students write in paragraphs.
- **Paragraphs can be uneven.** One paragraph might be 3 sentences, the next might be 8. AI makes them all roughly the same length.
- **The thesis doesn't have to be in the last sentence of the first paragraph.** It can show up wherever it naturally lands.
- **Conclusions can be short.** Students often rush their conclusions. A 2-3 sentence conclusion is fine and actually more realistic than a beautifully wrapped-up final paragraph.

### 5. Final sanity check

Before outputting, read through and ask yourself:

- Does any sentence sound like it came from a thesaurus? Simplify it.
- Are there more than two "transition words" (Furthermore, Moreover, etc.) in the whole piece? Cut them down.
- Is every paragraph roughly the same length? Vary them.
- Does the opening line sound like an AI essay? Rewrite it.
- Would a college student actually say this out loud? If not, rephrase it.
- Are there any words from the AI vocabulary blacklist (delve, tapestry, multifaceted, nuanced, paradigm, landscape, foster, leverage, facilitate, underscore, pivotal, comprehensive, utilize, moreover, furthermore, consequently, nevertheless, commendable)? Replace them.

## What NOT to do

- **Don't dumb it down.** Human doesn't mean stupid. Keep the ideas smart, just make the language natural.
- **Don't add slang or internet speak** unless the user's writing sample shows they use it. No "like" or "lowkey" or "fr" unless that's how they write.
- **Don't change the content or arguments.** You're reskinning the language, not rewriting the essay's ideas.
- **Don't make it too short.** Keep roughly the same word count as the input. Teachers notice when essays shrink.
- **Don't add fake typos.** That's not what "human" means. The messiness should be structural (sentence flow, comma usage, paragraph length) not surface-level errors.
- **Don't announce what you're doing.** Just output the rewritten text. No "Here's the humanized version" or explanations of changes unless the user asks.
