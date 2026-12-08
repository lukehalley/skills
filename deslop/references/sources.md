# Sources

Deslop merges four sources, ranked in this order when they disagree. Everything here is paraphrased and reorganised, apart from short quoted trigger phrases and a handful of before-and-after examples kept from humanizer and stop-slop. Not affiliated with any of the authors.

1. **LLM UI Smells**, a gist by birep. The motivated-move test, the eight UI smells and the pre-ship checklist. https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb
2. **Deslop**, a ui-skills.com collection of eleven writing skills. https://www.ui-skills.com/collections/deslop. Rules taken from:
   - [ehmo/slopbeth](https://github.com/ehmo/slopkit) (MIT): never invent, leave slots, density and portability tests, the one-fifth over-editing warning, false ranges, keeping passive voice in policy writing.
   - [ehmo/slopgent](https://github.com/ehmo/slopkit) (MIT): the rules for an agent's own replies.
   - [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) (MIT): detect-only mode, colon reveals, faux-insight setups.
   - [elithrar/anti-slop](https://github.com/elithrar/dotfiles/tree/main/.agents/skills/anti-slop) (MIT): tells are candidates, not proof; what to keep.
   - [cursor/unslop](https://github.com/cursor/plugins) (MIT, Lauren Tan): abstract metaphor nouns, colons as connectors, the telegraphic over-correction.
   - [Aboudjem/humanizer](https://github.com/Aboudjem/humanizer-skill) (MIT): vocabulary tiers, synonym cycling, the treadmill, machine leftovers like citation markup, naming the reader first, distrusting self-scores.
   - [jalaalrd/anti-ai-slop-writing](https://github.com/jalaalrd/anti-ai-slop-writing) (MIT): extra jargon, channel formatting.
   - [aashaexo/humanize](https://github.com/aashaexo/soundshuman) (MIT): fidelity as a score dimension, folder audits on a clean git tree.
   - [stephenturner/deslop](https://github.com/stephenturner/skill-deslop) (MIT): coined concept labels, patronising analogies, listicles in disguise, analogy stacking.
3. **Humanizer** by Siqi Chen. The core prose catalogue (staging, rhythm, inflation, formatting, chat leftovers, wrong reader) and its "when not to act" rules. Its patterns come from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WikiProject AI Cleanup). https://github.com/blader/humanizer
4. **Stop Slop** by Hardik Pandya. Throat-clearing and jargon lists, false agency, narrator distance, the five-dimension score. https://github.com/hardikpandya/stop-slop

Deslop also reads the `unslop-ui` skill's rules when that skill is installed. Its real-state test for badges is paraphrased in [ui.md](ui.md); nothing else from it is copied here.

## Licence notices

Humanizer and Stop Slop are MIT licensed. Their notices:

```
Copyright (c) 2025 Siqi Chen
Copyright (c) 2025 Hardik Pandya

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
