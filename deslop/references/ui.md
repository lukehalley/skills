# UI smells

The UI half of deslop. Rank 1 of the four sources, so these rules win any clash with the prose rules when the text sits inside an interface.

Source: birep's [LLM UI Smells](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) gist, paraphrased, plus the real-state test from the `unslop-ui` skill.

## The motivated move

A film director who pans across a scene had better be following something that matters to the story. A pan for its own sake is the director showing off. Interfaces work the same way: every animation, gradient, border, badge, icon and line of copy has to do one of three jobs.

1. Tell the person where they are.
2. Tell them the state of something.
3. Point them at what to do next.

If it does none of those, it's an unmotivated move. Cut it. "It looked too plain without it" isn't a motive.

## Why models make UI slop

Knowing the cause tells you where to look.

- **The average.** A model picks the most likely next choice, so an unguided page lands on the mean of every Tailwind template and Dribbble shot from 2019 to 2024: indigo gradients, rounded cards, Inter, a three-column feature grid.
- **Looking busy scores well.** Raters skimming outputs reward pages that look high effort at a glance, so flourish wins over quiet function.
- **Prompt leakage.** The model can't separate what it was told from what the user needs to read. Tell it "run this client side" and the header says "100% client-side processing".

## The smells

### 1. Mono eyebrows and tactical furniture

Tiny uppercase, letter-spaced, monospace labels over every heading or card: `01 — OVERVIEW`, `// SYSTEM STATUS: OPTIMAL`, `ACTIVE | 37 UNITS`. They try to make a plain container look technical.

Fix: delete them. A heading that says "Project settings" doesn't need `// 02 CONFIGURATION MODULE` above it. Monospace stays for real terminal output, code, IDs and serial numbers.

### 2. Context leaking into copy

The interface explains its own build, architecture or brief to someone who never asked:

- "Built with Hugo. Written from Neovim."
- "All files processed locally in your browser" on an internal tool.
- "One campus. One app." (the client's brief, pasted onto the screen)
- "Real services, no mocks." in test names.
- "Your upload is in the queue." / "Not processed yet." (the server's state, not the person's)
- `[Save 3 contacts as known people]` (a database value, `relation: known`, turned into a label)

Fix: read every string as the person using the screen. If they don't care about the stack, the brief or the schema, delete it, or rewrite it in terms of what they're doing ("Uploading 3 of 5").

### 3. Fake telemetry

Pulsing green dots, `LIVE`, `SYNCED`, `SYSTEM READY`, `VERIFIED` and `ACTIVE` pills on things that are always that way: an `ACTIVE` badge on a profile that's active whenever you're logged in, a `VERIFIED` pill on an internal logo.

Fix: badges are for states that change and that the person needs to notice: `Disconnected`, `Error`, `Syncing 3 items`. A normal, permanent state gets no badge. Only animate one while a background process is actually running.

Real-state test: the badge or dot renders from a condition or a value (`{isLive && ...}`, `status === "online"`, a query result). Markup that always renders the same fixed text is decoration.

### 4. Purple and aurora by default

An indigo or violet primary (`#6366f1`, `#8b5cf6`) nobody asked for, 135° gradients, big blurred colour blobs behind the hero, gradient text, coloured glows.

Fix: strong neutrals and one deliberate brand accent. Use a flat colour wherever a gradient isn't carrying meaning. Take the accent from the brand colour the code already defines; if there isn't one, go neutral and list "pick an accent" as a task. Don't make one up.

### 5. Fingernail cards and card inception

Cards with a notch or coloured tab poking out the top edge, cards inside cards inside cards, everything in a `repeat(auto-fit, minmax(280px, 1fr))` grid of identical bordered boxes. The model wraps content in a container because it can't build hierarchy any other way. A thick coloured stripe down one edge of a card is the same habit.

Fix: separate content with space, a divider rule or type contrast instead of another box. Removing a redundant wrapper (a card inside a card, a box around one child, the edge stripe) is in scope. Rebalancing the layout so the main workspace gets most of the room is the owner's call: list it as a task. Twelve identical rounded cards on a rigid grid is a red flag on its own.

### 6. Emoji and icon decoration

`🚀 Fast performance`, `✨ Smart workflows`, `💡 Pro tip`, a tinted square with an icon above every feature card.

Fix: no emoji in controls, navigation or headings. Where an icon helps, use one consistent single-weight set (Lucide, Phosphor, Heroicons) and only where the icon adds meaning: an icon button, a toolbar, a menu of actions where every item has one.

### 7. Performative copy

The screen reads like an insecure landing page.

- Verbs: elevate, supercharge, unleash, streamline, empower, unlock, transform, revolutionise.
- Taglines: "Experience the power of task management with our cutting-edge intuitive interface."
- Formulas: "It's not just a dashboard, it's your command center."
- A login screen with a slogan stack: "YOUR LANGUAGE SPACE. Thoughtful practice. Your pace. Your progress. Sign in to pick up where you left off."
- A hint beside a button that repeats the button: `[Add a reference]` "Add a reference to something whose value you know, then type its value."
- A disabled button whose label is an instruction: `[Select items to import]`.

Fix: literal, humble copy that names the thing and what it does.

| Slop | Plain |
|---|---|
| Supercharge your team's velocity with next-generation issue tracking. | Assign bugs, track progress and ship updates. |
| Welcome back, Alex! ✨ Ready to unleash today's potential? | Projects |
| `[Add a reference]` plus a sentence explaining it | `[Add a known value]` and no sentence |

The prose catalogue in [prose.md](prose.md) applies to every string on the screen too, at UI length: a section heading or card title stays at about five words.

### 8. The "tasteful AI" over-correction

Told to avoid purple, the model swaps to the next most average look: cream or oatmeal paper (`#FBF9F5`), a high-contrast editorial serif (Fraunces, Playfair, Cormorant) with JetBrains Mono, terracotta or sage accents, and `//` before technical headings.

Fix: match the look to the product and the people using it. An inventory tracker shouldn't look like an apothecary catalogue. When you remove a smell, don't swap in the next most likely replacement.

## Quick check before calling a screen done

| Check | Passes when | Red flag |
|---|---|---|
| Motive | Every animation, gradient and border shows state or hierarchy. | "It looked too plain without it." |
| Eyebrows | Mono tags only on real terminal output, code or serial numbers. | `01 // OVERVIEW · ACTIVE` above an H2 |
| Telemetry | Badges only for changing, important or non-default states. | Pulsing dot on a static thing, `Verified` on an internal app |
| Leakage | Copy talks about the person's task. | "Processed client-side", "Built with React" |
| Voice | Plain nouns and verbs. | Elevate, unleash, supercharge, seamless, intuitive, empower |
| Containers | Space and type contrast carry the layout. | A grid of identical rounded bordered cards |
| Icons | One set, each icon means something. | ✨ 🚀 🔥 in headings and buttons |

## Working on a UI

- **Your own files:** edit in place. Change copy and decoration, never layout structure, features, data or logic. Deleting is the default fix. A rewrite may only state what the code already shows: the product's own words, its feature names, the data bound to the screen. Never invent a number, speed, integration or benefit.
- **Empty states, errors and confirmations** stay, but get edited down to what happened and what to do next. No "Oops!".
- **Real steps keep their numbers** (checkout, install guide). Three feature cards don't need 01 02 03.
- **A live site you don't own, or a screenshot:** report only. List each smell with the exact string or element and the fix.
- **If you can render it** (a dev server, an HTML file), look at it after the edit at desktop and phone widths, and check nothing you removed was holding the layout up (a hidden start state, a timeout sized to a deleted animation).

Summary rule from the gist: if a choice only exists to show that its maker knew how to make it, delete it.
