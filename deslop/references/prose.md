# Prose tells

The writing half of deslop: every pattern from blader/humanizer (rank 3) and hardikpandya/stop-slop (rank 4), merged and de-duplicated, plus what the other skills in the ui-skills Deslop collection (rank 2) add. Where the sources disagree, the higher rank wins and the entry says so.

Patterns run strongest first. **Act on one sighting** for groups A and E, except in casual text (see [When not to act](#when-not-to-act)). A pattern marked *weak alone* needs other tells in the same passage before you touch it.

The test under all of them: every sentence you keep has to give the reader something they didn't already have, from earlier in the text or from the conversation around it.

## A. Staging instead of stating

The sentence signals that something matters instead of adding a fact. These are the strongest tells in current model prose.

### A1. Not X but Y

**Watch for:** not X but Y; not just / not only / not merely X, but Y; it's not X, it's Y; X rather than Y; the contrast split over two sentences ("This doesn't mean X. It means Y."); "The answer isn't X. It's Y."; "X isn't the problem. Y is."; "It feels like X. It's actually Y."; "stops being X and starts being Y"; a clipped negative tail that only adds emphasis ("..., no guessing", "..., no fluff"). A plain report isn't one: "tried it twice, no luck" is just what happened. Also the negative list: "Not a X. Not a Y. A Z." / "It wasn't X. It wasn't Y. It was Z."

**Why it's slop:** the negative half knocks down something nobody said, so the positive half sounds bigger. It adds weight, not a claim.

**Fix:** state Y. Keep a contrast only when the negative half corrects something the reader actually believes, or when both halves carry information.

> Before: It's not just about the beat riding under the vocals; it's part of the aggression and atmosphere. It's not merely a song, it's a statement.
>
> After: The heavy beat makes the song sound more aggressive.

> Before: Not because the technology is complex. Because people are complex.
>
> After: The technology is manageable. People aren't.

### A2. One-line closers, fragments and quotables

**Watch for:** a one-sentence paragraph that restates the one above; "That's the real win."; "That distinction matters."; "Read that again."; "Let that sink in."; "Full stop." / "Period."; the same closer after several sections; a line after an example that names what it showed ("This shows the importance of...", "The message was clear:"); a run of fragments ("No aesthetic prior. No nostalgia."); "[Noun]. That's it. That's the [thing]."; one word in caps or with full stops between words (every. single. day.); a closing "Overall" or "Ultimately" that repeats the verdict; any line that sounds like a pull quote; every paragraph ending on a punchy one-liner.

**Fix:** cut a closer that repeats. Keep a short sentence when it carries a new fact or consequence. Merge a row of fragments into one sentence with a specific claim. If a line sounds made for a poster, rewrite it as a plain statement.

> Before: Then AlphaEvolve arrived. It had no preference for symmetry. No aesthetic prior. No nostalgia for human taste. The old rules were gone.
>
> After: AlphaEvolve had no preference for symmetry or for designs that look human-made, so the old rules stopped applying.

> Before: Speed. Quality. Cost. You can only pick two. That's it. That's the trade-off.
>
> After: Speed, quality, cost: pick two.

### A3. Sayings that sound deep

**Watch for:** the real question is, at its core, in reality, what really matters, fundamentally, the deeper issue, the heart of the matter, X is the Y of Z, X becomes a trap, X isn't a tool but a mirror, the language of, the currency of, the architecture of. Also vague declaratives that announce weight without naming the thing: "The reasons are structural.", "The implications are significant.", "The stakes are high.", "The consequences are real.", "This is the deepest problem."

**Fix:** replace the saying with the specific claim. If the text never names the specific implication, either find it or cut the sentence.

> Before: Symmetry is the language of trust. Efficiency becomes a trap when teams forget the human layer.
>
> After: Symmetric layouts often feel more predictable to users. Teams can over-optimise workflows and miss how people use them.

### A4. Run-ups before the point

**Watch for:** Let's dive in, let's explore, let's break this down, here's what you need to know, now let's look at, without further ado, heads up, quick note, Honestly?, Look, Here's the thing, The thing is, Let's be honest, Real talk, Here's what/why/this/that [X], The uncomfortable truth is, It turns out, The truth is, Let me be clear, I'll say it again, I'm going to be honest, Can we talk about, Here's the problem though, What if [reframe]?, Think about it:, Here's what I mean:, a paragraph that starts with "So". Also "the part" standing in for a named thing: the hard part is, the part that matters, the part worth sharing.

**Fix:** remove the run-up and make the point. "Honestly" or "look" inside a casual sentence is normal speech; the tell is the standalone opener before a routine claim. Name the thing instead of "the part". Leave a literal part alone (one part of a multipart upload).

> Before: Is it worth the price? Honestly? It depends on how often you'll use it.
>
> After: Whether it's worth the price depends on how often you'll use it.

### A5. Faux insight and colon reveals

**Watch for:** "This is the part most people skip", "What most people get wrong", "Here's what nobody tells you", "The part everyone misses:", "The best part: it learns.", "The result?", a colon used mid-sentence as a drumroll. Also asserted clarity: "The reality is simpler", "History is unambiguous on this point", "The real story is".

**Fix:** state the claim as a plain sentence. A colon goes before a list, an example or a quote, not as a drumroll.

> Before: The part everyone misses: distribution is the real moat.
>
> After: Distribution is the moat.

### A6. Answering around the question

**Watch for:** "There are several ways to", "There are a few things to consider", "In general,", "Generally speaking,"; fake balance ("On one hand... on the other hand...") when the writer has a view; a both-sides wrap-up on a question the piece already answered.

**Fix:** answer first. If the writer has a view, state it.

### A7. Arguing with no one

**Watch for:** This isn't (mainly) about, I'm not saying, To be clear, Don't get me wrong, This is not to say, Some might say... but, A tempting approach would be, One might be tempted to, You might think... but, It would be easy to just.

**Fix:** remove the defence. If it hides a real claim, state the claim. Keep an objection the text names and answers in full, and an option a real reader would weigh up. Several unrelated rejections in a row is a stronger sign than one.

> Before: Session tokens are rotated every 24 hours. A tempting approach would be to rotate them by restarting the auth service on a cron job, but that would drop every active session. Rotation happens in place, and clients refresh transparently.
>
> After: Session tokens rotate in place every 24 hours, and clients refresh transparently.

## B. Rhythm by rule

Shapes and punctuation applied everywhere, whether the meaning asks for them or not.

### B1. Forced triads

Ideas arriving in threes to sound complete: "innovation, inspiration and insights", three parallel examples, three short facts then a lesson.

**Fix:** check each item adds a distinct idea. Merge, keep the strongest, or change the shape. **Keep three real items when the meaning has three.** (stop-slop says use two items or one, always; humanizer outranks it, so a real list of three stays.)

> Before: A career can look promising and fail. A relationship can feel important and end. A skill can take years and remain useless. These decisions rarely explain themselves.
>
> After: A career can look promising and still fail, and the same goes for a relationship or a skill that took years to learn. These decisions rarely explain themselves.

### B2. Metronome rhythm

Three sentences in a row of the same length, staccato stacks of short sentences, several sentences starting with the same word ("She noted the door. She noted the lock. She filed both away."), every paragraph three or four sentences, every section opening "X is a...", every paragraph running topic, explanation, example, transition.

**Fix:** merge, split or start with the action so the lengths vary. Don't ban the repeated word; a writer repeats an opening on purpose sometimes ("She came. She saw. She conquered.").

### B3. False ranges

**Watch for:** "from innovation to implementation to cultural transformation", "from beginners to experts", "Whether you're a founder, marketer or creator".

**Fix:** list the actual items, or name the real reader.

### B4. Listicles in disguise and the treadmill

**Watch for:** "The first wall is... The second wall is...", "Firstly... Secondly..." in running prose; one idea restated paragraph after paragraph, often flagged by "In other words,", "Put simply,", "Essentially,", "That is to say,".

**Fix:** use a real list or real prose. Swap test: if two paragraphs could trade places with no loss, they don't build on each other. Merge them.

### B5. Dashes as the universal joint

**Rule:** no em dashes (—) or en dashes (–) used as dashes in the final text, and no ` -- ` either. Use a full stop, comma, colon or brackets, or rewrite the sentence. Leave hyphens and dashes inside code, commands, paths, URLs and number ranges alone.

**Exception:** a writing sample or the user's own style rules beat this. If the writer uses dashes, keep them at about their rate. If their rules allow a spaced hyphen, that's their punctuation, keep it.

A single dash in otherwise clean text is *weak alone*. A text full of them isn't.

### B6. Stacked qualifiers (*weak alone*)

**Watch for:** to be fair, it's also possible, could potentially, might arguably, in some cases it may, this is an inference.

**Fix:** keep a qualifier only when the meaning needs it. Keep scope statements, legal and safety notices and real corrections. A lone "perhaps" or "tends to" is a human habit.

> Before: It could potentially possibly be argued that the policy might have some effect on outcomes.
>
> After: The policy may affect outcomes.

### B7. Hyphenated pairs after the noun (*weak alone*)

"The report is high-quality, the process is well-documented." Keep the hyphen before a noun ("a high-quality report"), drop it after ("the report is high quality"). Words that always take one (third-party, cross-functional) keep it.

### B8. Wh- openers and lazy extremes (*weak alone*)

Sentences that open on What, When, Where, Which, Who, Why or How as a run-up ("What makes this hard is..."), and every / always / never / everyone / nobody doing vague work.

**Fix:** lead with the subject or name the constraint ("The constraint is..."). Swap the sweeping word for the specific case. (stop-slop bans these outright; at rank 4 it only flags them, so act when they cluster.)

## C. Inflation and borrowed authority

The fact underneath is usually fine. Keep it and strip the dressing.

### C1. Model words

Three tiers, because some words are near proof and others only count in a crowd.

- **Near proof alone:** delve, tapestry, testament, multifaceted, realm, interplay, intricate, meticulous, garner, bolstered, underscore (verb), showcase, rest assured, aforementioned, spearheading.
- **Count at two or more per paragraph:** crucial, pivotal, robust (figurative), seamless, foster, notably, moreover, additionally, enhance, enduring, vibrant, valuable, align with, highlight (verb), landscape (abstract), gate/gated (figurative), quietly, leverage, elevate, empower, unlock, supercharge, comprehensive (about its own output).
- **Never alone:** key, important, significant.
- **Business jargon, replace on sight:** deep dive, game-changer, navigate (challenges), unpack, lean into, double down, circle back, moving forward, on the same page, bridge the gap, move the needle, "this is where X comes in".

**Fix:** use the plain word: handle, explain, accept, situation, important, commit, next, agreed. A formal word outside these lists isn't a tell. If the plain word is worse, keep the original. Vocabulary tells date fastest with each model release; the structural ones in groups A and B last longer.

> Before: Additionally, a distinctive feature of Somali cuisine is the incorporation of camel meat. An enduring testament to Italian colonial influence is the widespread adoption of pasta in the local culinary landscape.
>
> After: Somali cuisine also includes camel meat. Pasta, introduced under Italian rule, is still common, especially in the south.

### C2. Empty adverbs

**Watch for:** really, just, literally, genuinely, honestly, simply, actually, deeply, truly, fundamentally, inherently, inevitably, interestingly, importantly, crucially, and filler phrases: at its core, in today's [X], it's worth noting, at the end of the day, when it comes to, in a world where, the reality is.

**Fix:** cut intensifiers, softeners and filler. Keep an adverb that carries a fact ("runs daily", "saves automatically", "processed locally") or sets scope ("only", "nearly", "probably", "mostly"). Cutting those changes the claim. (stop-slop says kill every adverb; humanizer and the collection outrank it, so only the empty ones go.)

Also watch for a leftover hedge ("to some extent", "in some ways", "arguably") sitting next to a flatly confident claim. Pick one: the hedge or the confidence.

### C3. Inflated significance

**Watch for:** stands as a testament, a pivotal moment, plays a key role, marking or shaping the, underscores its importance, reflects a broader, lasting legacy, setting the stage for, evolving landscape, indelible mark; "Despite these challenges... continues to thrive"; stock sections called Challenges and Legacy or Future Outlook; the future looks bright, exciting times ahead, a step in the right direction.

**Fix:** keep the fact, drop the significance. End on the last concrete fact.

> Before: The Statistical Institute of Catalonia was officially established in 1989, marking a pivotal moment in the evolution of regional statistics in Spain.
>
> After: The Statistical Institute of Catalonia was set up in 1989.

### C4. Vague connection

**Watch for:** associated with, in connection with, linked to, tied to. "He was associated with the leadership of ExampleCorp" hides whether he was CEO, a director or a consultant.

**Fix:** name the relationship. If you don't know it, leave the vague wording; don't guess.

### C5. Shallow -ing tails

**Watch for:** highlighting, underscoring, emphasising, ensuring, reflecting, symbolising, contributing to, cultivating, fostering, encompassing, showcasing, bolted onto a plain fact.

**Fix:** keep the fact; keep the -ing phrase only if the source supports what it claims.

> Before: The temple's palette of blue, green and gold resonates with the region's natural beauty, symbolising Texas bluebonnets, the Gulf of Mexico and the diverse Texan landscapes, reflecting the community's deep connection to the land.
>
> After: The temple is painted blue, green and gold to evoke Texas bluebonnets and the Gulf of Mexico.

### C6. Sales language

**Watch for:** rich (figurative), profound, exemplifies, commitment to, natural beauty, nestled, in the heart of, groundbreaking, renowned, featuring, diverse array, breathtaking, must-visit, stunning, cutting-edge, next-generation, world-class.

**Fix:** say what the thing is.

> Before: Nestled within the breathtaking region of Gonder in Ethiopia, Alamata Raya Kobo stands as a vibrant town with a rich cultural heritage.
>
> After: Alamata Raya Kobo is a town in the Gonder region of Ethiopia.

### C7. Borrowed authority

**Watch for:** experts argue, observers have cited, industry reports, some critics, several publications; a list of outlets someone was "featured in"; follower counts as proof.

**Fix:** name the real source and what it said, or cut the claim. A missing citation alone isn't a tell; most writing is unsourced.

### C8. Avoiding is, are and has

**Watch for:** serves as, stands as, functions as, acts as, marks, represents; boasts, features, offers, maintains; refers to.

**Fix:** use is, are and has.

> Before: Gallery 825 serves as LAAA's exhibition space. The gallery features four separate spaces and boasts over 3,000 square feet.
>
> After: Gallery 825 is LAAA's exhibition space. It has four rooms and more than 3,000 square feet.

### C9. Synonym cycling

The same thing gets a new name each time: "the artist... the visionary creator... the non-conformist painter", "The agent reviews the draft. The assistant scores the piece."

**Fix:** one name per thing. "The agent reviews the draft, scores it and suggests fixes." Never vary a technical term (`useEffect` stays `useEffect`).

### C10. Coined labels and clever metaphors

**Watch for:** invented concept names ending in -paradox, -trap, -creep, -divide, -vacuum or -inversion ("the supervision paradox", "workload creep"); abstract metaphor nouns (substrate, wedge, vector, nexus, paradigm, flywheel, north star, ratchet, and primitive, harness, surface or scaffolding when they aren't the technical term); costume metaphors ("a bug wearing the costume of an optimisation"); one image reused all through a piece; patronising analogies ("Think of it as...", "It's like a...", "Imagine a world where..."); a stack of historical analogies ("Apple didn't build Uber. Facebook didn't build Spotify.").

**Fix:** describe the thing plainly, or define the term once if the piece needs it. Use one example and look at it properly. A concrete mechanism or number beats an analogy.

### C11. Claims the source doesn't make

Copy that promises more than the facts: "we will review", "we'll follow up within 24 hours", "secure", "auditable", "resilient", "enterprise-grade", when nothing in the source says so.

**Fix:** cut the promise, or leave a slot (`[owner]`, `[deadline]`) for the writer to fill. Never write that something works, is tested or is guaranteed unless the source shows it.

## D. Hiding the person

### D1. False agency

Inanimate things doing human verbs so nobody has to be named: "the complaint becomes a fix", "the decision emerges", "the culture shifts", "the data tells us", "the market rewards", "a bet lives or dies in days", "the conversation moves toward".

**Fix:** name who did it. "The team fixed it that week." If no one specific fits, use "you".

### D2. Narrator from a distance

Floating above the scene: "Nobody designed this.", "This happens because...", "People tend to...".

**Fix:** put the reader in it. "You don't sit down one day and decide to..." beats "Nobody designed this." "You" beats "people".

### D3. Passive voice and missing subjects (*weak alone*)

"Mistakes were made.", "It is believed that", "No configuration file needed."

**Fix:** use active voice when it makes the actor clearer. Passive is fine when the actor doesn't matter, and it's normal in policy, legal and incident writing ("Logs must be kept for seven years"). (stop-slop wants a human subject in every sentence; the collection outranks it here.)

## E. Leftovers from the chat and the draft

Remove these on sight.

### E1. Chatbot residue

**Watch for:** I hope this helps, Of course!, Certainly!, Great question!, You're absolutely right, Would you like..., Want me to...?, Should I continue?, Let me know if..., Here is a..., I'd be happy to.

**Fix:** remove the wrapper, keep the content. The clearest tell there is, and the easiest to miss when it wraps real content. A plain "let me know" in a normal message predates chatbots.

### E2. Knowledge-limit disclaimers and guesses

**Watch for:** as of [date], up to my last training update, while specific details are limited, based on available information, not widely documented, maintains a low profile, likely [grew up / studied], it is believed that.

**Fix:** say what the source doesn't show, or cut the sentence. Never fill the gap with a plausible guess.

### E3. Writing about the document

**Watch for:** a heading restated in the first sentence under it; "In this section, we'll...", "Let me walk you through...", "As we'll see...", "The rest of this essay explains...", "I want to explore...", "Hint:", "Plot twist:", "Spoiler:", "You already know this, but", "But that's another post"; what the text replaced ("was added to replace"); how it was put together ("compiled from", "anything unconfirmed is flagged rather than guessed"); a layout the reader can already see ("the table below compares").

**Fix:** let the text move without announcing itself. Mention earlier versions only in changelogs and migration notes. Keep a source credit the reader can follow and a caveat that changes what they should do.

> Before: The figures below are drawn from each vendor's published pricing; anything we could not confirm is flagged rather than guessed.
>
> After: Prices are each vendor's published rate. Two vendors publish nothing; call them.

### E4. Performed sincerity

"I promise", "They exist, I promise", "creeps in", "This is genuinely hard", "This is what leadership actually looks like", "actually matters", "And yes, since we're being honest", "This isn't a rant; it's a diagnosis". Telling the reader something is hard, honest or important instead of showing it.

**Fix:** show the specific thing that makes it hard, or cut the line.

### E5. Machine leftovers

Remove on sight, even in otherwise clean text, except placeholders:

- Placeholders: `[Your Name]`, `[Company]`, `2025-XX-XX`. Fill one only if you know the value. Otherwise leave it and flag it in the report; deleting it loses the slot. Slots you added yourself are flagged the same way.
- Chatbot citation markup: `citeturn0search0`, `contentReference[oaicite:0]`, `oai_citation`, `[cite: 1]`.
- Tracking tags on links: `utm_source=chatgpt.com`, `utm_source=openai`.
- Invisible characters: zero-width space (U+200B), zero-width joiner (U+200D), soft hyphen (U+00AD), Cyrillic letters that look Latin.
- Leaked reasoning: "Let me think", "Step 1:" in a finished answer, "As an AI".

For a file, search for the invisible ones with a script (`grep -nP '[\x{200B}-\x{200D}\x{00AD}\x{FEFF}]'`); you can't see them by reading.

## F. Formatting by rule

Decoration on every item. Templates make clean formatting too; the tell is that it's everywhere.

### F1. Decorative bold and labelled lists

Bold on words that need no emphasis, and lists where every item has a bold label and a colon.

**Fix:** remove the bold. Turn a labelled list into prose when the labels add nothing.

> Before:
> - **User experience:** The user experience has been significantly improved with a new interface.
> - **Performance:** Performance has been enhanced through optimised algorithms.
>
> After: The update adds a new interface and faster algorithms.

### F2. Decorative headings

Title Case On Every Word, emoji or arrows in headings and list items, a horizontal rule between every section, a top heading that repeats the title, headings written for effect ("The decision, on one screen") instead of naming what's below ("How the six options compare").

**Fix:** sentence case, no decoration, the title once.

### F3. Curly quotes (*weak alone*)

Curly quotes where the target format uses straight ones. Most editors curl automatically.

### F4. Formatting that doesn't fit the channel

Markdown `**bold**` and headings in places that won't render them (email, DMs, LinkedIn, SMS); "🧵" or "Thread:" openers; more than two hashtags; ✅ or 🔥 as bullets; headings phrased as questions ("Why is Y important?"); "As a [role], I..." openers.

**Fix:** format for where the text will be read. A message is plain sentences. If you can't tell where it'll be read, keep the formatting the input already uses.

## G. Writing for the wrong reader

### G1. Re-explaining what the reader knows

Only act when you can see the conversation around the text or it's clearly a reply. A reply that restates the problem, walks through the diagnosis and lays out the evidence before it gets to the decision, with the answer in the last line.

**Fix:** lead with the decision. Keep only the reasoning that would change whether the reader agrees: usually one fact they lack and any link they need. Leave the proof for the ticket or doc.

> Before: Yeah, you're right, this works around the issue rather than fixing it. The real fix is in `MergeService`: when we move a child under a new parent, it should update `pipeline_id` along with `parent_id`. [three more sentences of diagnosis] Since `MergeService` is shared, I'd rather open a separate ticket than widen this PR.
>
> After: Agreed, it's a workaround. I'll keep this PR account-specific and open a ticket for the `MergeService` fix and backfill, since that code is shared across accounts.

## Restraint

Over-editing good writing is as much a failure as leaving slop in. The collection skills agree on this more than on anything else.

- **Could the writer defend this choice?** If yes, keep it. A tell is a candidate, not proof.
- **Keep what's earned:** a fragment after a long sentence ("Not flagged after the fact. Removed."), deliberate parallelism ("You can have either. You can't have both."), a closing line that adds something, first-person conviction.
- **Watch how much you change.** If you're rewriting more than about a fifth of a text that already reads as human, stop and recheck each edit.
- **Don't swap one formula for another.** Clipped aphorisms, tidy triads, forced contrasts, dramatic fragments and consultant voice are slop too. So is the over-correction: telegraphic notes with the articles and verbs stripped out, arrows for "leads to". Write whole sentences.
- **Don't add personality you can't back up.** No invented "debugging at 2am with a cold coffee", no slang, jokes or confessions the writer's sample doesn't support, no detector tricks like deliberate typos. Plain isn't folksy.

## When not to act

- Inside a quotation, a title, a proper name, or a passage that discusses the phrase instead of using it.
- Salutations, sign-offs and a plain "let me know" in a message.
- Text written before 30 November 2022 isn't AI-written.
- Informal text (chat, comments, rants, reviews) is often human already. Lowercase, "lmk", fragments and "Worst. Service. Ever." are its register. Leave it unless you find two unrelated tells, or any chatbot residue. Keep the writer's anger at full strength.
- People who judge by feel do little better than chance, and human writers pick up model habits. Look for several tells together before acting on weak ones.

Keep the details that carry a writer's voice unless they hurt the meaning:

- A specific, odd detail: a real address, a strange quote, "the lawyer who used to work upstairs from my dentist".
- Mixed feelings and loose ends: "I think this is mostly good, but it bothers me, and I can't say why."
- Dated references: slang, memes, in-jokes from one year and one crowd.
- A first-person choice the writer can explain.
- A real aside or self-correction in brackets.
