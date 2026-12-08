# skills

Claude skills. Each folder is one skill.

## 1. Skills

| Skill | What it does |
|---|---|
| [`deslop`](deslop/SKILL.md) | Strips AI slop from text or an interface in one pass. Rewrites prose so it reads like a person wrote it, and cuts unmotivated UI decoration and leaked prompt copy. Works on pasted text, files, doc folders, components, pages and screenshots. Run `/deslop`, or `/deslop --check` to diagnose without changing anything. |
| [`enterprise-deal`](enterprise-deal/SKILL.md) | Enterprise sales coach built from Jen Abel's method on Lenny's Podcast (the $1M to $10M ARR playbook). Deal review, price and structure, proposals and champion kits, objections, cold notes to executives, call review, first enterprise hire. Run `/enterprise-deal`. |

## 2. Install

Claude Code:

```
git clone https://github.com/lukehalley/skills.git
cp -r skills/<skill> ~/.claude/skills/
```

Claude apps: zip the skill folder and upload it as a custom skill in
Claude's settings.

## 3. Sources

`enterprise-deal` paraphrases one episode of Lenny's Podcast: "Sell the
alpha, not the feature": The enterprise sales playbook for $1M to $10M
ARR, with Jen Abel (9 November 2025).
[Listen](https://podcasts.apple.com/us/podcast/sell-the-alpha-not-the-feature-the-enterprise/id1627920305?i=1000735957465).
Quotes are short and attributed. The method is Jen Abel's. This repo is
not affiliated with Jen Abel, Jellyfish or Lenny's Podcast.

`deslop` merges and paraphrases four sources, ranked in this order when
they disagree: birep's
[LLM UI Smells](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)
gist, the ui-skills.com
[Deslop collection](https://www.ui-skills.com/collections/deslop),
[blader/humanizer](https://github.com/blader/humanizer) (MIT) and
[hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) (MIT).
Credits and licence notices are in
[`deslop/references/sources.md`](deslop/references/sources.md). Not
affiliated with any of them.
