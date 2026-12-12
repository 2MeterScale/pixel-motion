# pixel-motion

Agent skills (Agent Skills format, usable from any compatible agent harness) for animating pixel-art characters in code: timing, key poses, weight, smears, impacts, secondary motion and quiet acting, plus a review step that measures the motion as numbers instead of judging a still strip. They are written for acts drawn in code with [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx), but the rules (hold lengths, hit-stop, smear counts, settle values) apply to any frame-by-frame pixel animation.

## Install

Each skill is a folder with a `SKILL.md` (Agent Skills format). Install all nine side by side in one skills directory, keeping the real files in one place and linking to them.

| Harness | Project | User |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex CLI | `.agents/skills/` | `~/.agents/skills/` |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` | `~/.gemini/skills/` or `~/.agents/skills/` |
| OpenCode, Goose | `.agents/skills/` (also `.claude/skills/`) | `~/.agents/skills/` |
| VS Code / Copilot | `.github/skills/` | `~/.copilot/skills/` |

Example: `ln -s "$PWD"/skills/* ~/.claude/skills/`. If your harness has no skills, add one line to its always-on file (AGENTS.md or equivalent): "for pixel-art animation work, read `skills/pixel-motion/SKILL.md` first". Tool-by-tool differences: `skills/pixel-motion/references/harnesses.md`.

`measure.mjs` needs Node.js 18+ and a pixelfx checkout (`node measure.mjs <category>/<name> --root <pixelfx folder>`). `example-punch.js` and `smear.js` are written against pixelfx's act format.

## Skills

- `pixel-motion` - entry point: the order of work and which department to call; `example-punch.js` is one act that passes every check.
- `pixel-motion-timing` - unequal holds written before the poses; startup, active and recovery.
- `pixel-motion-posing` - key poses that change the outline at small sizes.
- `pixel-motion-weight` - jumps, falls, landings, heavy and light bodies.
- `pixel-motion-smears` - the one stretched drawing between two poses (`smear.js`).
- `pixel-motion-impact` - contact drawing, hit-stop, carry-through and recoil.
- `pixel-motion-secondary` - lag, overlap and settle for parts that follow the body.
- `pixel-motion-quiet-acting` - idle, breathing, weight shifts and slow turns.
- `pixel-motion-review` - measure the act (`measure.mjs`) and compare against the rules before showing it.

## How they fit

`pixel-motion` routes to the others. For an attack: timing, then posing, weight, smears and impact, with secondary motion last; for an act with no blow use quiet-acting instead. `pixel-motion-review` always runs last. There are no unit tests in this set; the review script is the check.

Numbers in the skills come from the published tutorials and the MIT skill listed in `skills/pixel-motion/SOURCES.md` and `THIRD_PARTY.md`, or are marked as starting values.

## License

MIT, see `LICENSE`. Outside sources are credited in `THIRD_PARTY.md`.

---

## 日本語

コードで描くドット絵キャラクターのアニメーション用エージェントスキル集です。タイミング、キーポーズ、重さ、スミア、衝撃、二次運動、静かな演技、そして動きを数値で測るレビューを含みます。[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) 向けに書いてありますが、規則自体はコマ打ちのドット絵全般に使えます。

導入: `skills/` の中身を、使う道具のスキル置き場（上の表）に並べて置きます。入口は `pixel-motion` です。`measure.mjs` は Node.js と pixelfx が必要です。出典は `skills/pixel-motion/SOURCES.md` と `THIRD_PARTY.md`。ライセンスは MIT です。
