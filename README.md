# Brand Voice Skills

**Keep your brand voice consistent — even when AI writes for you.**

Using AI for content but your brand is starting to sound... generic? Different every time? Like everyone else? 95% of companies have brand guidelines, but only 25% actually enforce them. This skill fixes that.

This Agent Skill teaches AI to:
- **Read your voice profile** from a simple `BRAND_VOICE.md` file
- **Apply your tone, vocabulary, and style** consistently
- **Flag off-brand content** before you publish
- **Adapt to channels** (email vs. social vs. website)

Works with Claude Code, Codex CLI, OpenClaw, and any Agent Skills-compatible tool.

---

## Installation

### npx skills

```bash
npx skills add git@github.com:mcltyl/brand-voice-skills.git
```

### Manually

#### Claude Code

Add the contents of this repo to a `/.claude` folder in the root of your project.

#### OpenCode

```bash
git clone https://github.com/mcltyl/brand-voice-skills.git ~/.opencode/skills/brand-voice-skills
```

#### OpenClaw

```bash
git clone https://github.com/mcltyl/brand-voice-skills.git ~/.openclaw/skills/brand-voice-skills
```

## Skills

| Skill | Description |
|-------|-------------|
| [brand-voice](skills/brand-voice) | Maintain consistent brand voice using a BRAND_VOICE.md profile. |

---

## Quick Start (5 minutes)

### Step 1: Create Your Voice Profile

Create a file called `BRAND_VOICE.md` in your project root:

```markdown
# Brand Voice Profile

## Brand Identity
**Brand Name:** Acme Inc
**Target Audience:** Small business owners

## Voice Attributes (1-5)
| Attribute | Level |
|-----------|-------|
| Formal ↔ Casual | 3 |
| Serious ↔ Playful | 2 |

## We Sound Like:
- A helpful expert friend
- Confident but approachable

## We Don't Sound Like:
- Corporate robot
- Pushy salesperson

## Words We Use:
- "simple", "straightforward", "you"

## Words We Avoid:
- "synergy" → "working together"
- "leverage" → "use"
- "utilize" → "use"

## Style:
- Contractions: Yes
- Exclamation marks: Sparingly
- Emoji: Never
```

### Step 2: Ask AI to Write

Now when you ask for content, the AI will:
1. Read your `BRAND_VOICE.md`
2. Apply your rules
3. Flag anything off-brand

### Step 3: Refine Over Time

Add more examples and rules as you notice patterns.

---

## Full Template

For a complete voice profile, use this template:

```markdown
# Brand Voice Profile

## Brand Identity

**Brand Name:** [Your brand]
**Tagline:** [Your tagline]
**Industry:** [Your industry]
**Target Audience:** [Who you talk to]

## Voice Attributes

Rate 1-5 (1 = left, 5 = right):

| Attribute | Level (1-5) | Notes |
|-----------|-------------|-------|
| Formal ↔ Casual | | |
| Serious ↔ Playful | | |
| Reserved ↔ Enthusiastic | | |
| Technical ↔ Simple | | |
| Traditional ↔ Modern | | |

## Tone Guidelines

### We Sound Like:
- [Descriptor 1]
- [Descriptor 2]
- [Descriptor 3]

### We Don't Sound Like:
- [Anti-descriptor 1]
- [Anti-descriptor 2]

## Vocabulary

### Words We Use:
- [Word 1]
- [Word 2]

### Words We Avoid:
- [Word 1] → Use [alternative] instead
- [Word 2] → Use [alternative] instead

## Grammar & Style

- **Contractions:** Yes/No
- **Exclamation marks:** Rarely/Sometimes/Often
- **Emoji:** Never/Sparingly/Freely
- **Sentence length:** Short/Medium/Varied
- **Oxford comma:** Yes/No

## Sample Phrases

### On-Brand:
> "Example of your ideal voice"

### Off-Brand:
> "Example of what NOT to write"
❌ Why: [Explanation]

## Channel Rules

### Email
- [Email-specific rules]

### Social Media
- [Social-specific rules]
```

---

## Examples

### Voice Profile: Casual Tech Startup

```markdown
## Voice Attributes
| Attribute | Level |
|-----------|-------|
| Formal ↔ Casual | 4 |
| Serious ↔ Playful | 4 |

## We Sound Like:
- Your smart friend who happens to know tech
- Excited but not hype-y

## Words We Avoid:
- "enterprise-grade" → "reliable"
- "leverage" → "use"
- "best-in-class" → "really good"
```

**Output:**
```
❌ Off-brand: "Our enterprise-grade solution leverages 
best-in-class technology."

✅ On-brand: "We built something reliable that actually works. 
Crazy, right?"
```

### Voice Profile: Professional Services

```markdown
## Voice Attributes
| Attribute | Level |
|-----------|-------|
| Formal ↔ Casual | 2 |
| Serious ↔ Playful | 2 |

## We Sound Like:
- Trusted advisor
- Expert who explains clearly

## Words We Use:
- "partner", "guide", "support"
```

**Output:**
```
❌ Off-brand: "Hey! We're super pumped to help you crush your goals!"

✅ On-brand: "We're here to guide you through the process and 
support your team at every step."
```

---

## How It Works

```
1. AI reads BRAND_VOICE.md
        ↓
2. Understands your tone, vocabulary, style
        ↓
3. Generates content following rules
        ↓
4. Checks output against profile
        ↓
5. Flags any off-brand elements
        ↓
6. Delivers on-brand content
```

## Voice Check Output

When content might be off-brand:

```
⚠️ Voice Check:
- Used "utilize" — your profile says use "use" instead
- Tone feels too formal (level 1) — your profile is level 3
- Added exclamation mark — your profile says "sparingly"

Revised version: [corrected content]
```

---

## Tips

### Start Simple
You don't need to fill every field. Start with:
- Voice attributes (just 2-3)
- We sound like / don't sound like
- 5 words to avoid

### Add Examples Over Time
When you see off-brand output, add it to your "Off-Brand" examples with notes on why.

### Channel-Specific Rules
Your Twitter voice might be more casual than your website. Add channel sections as needed.

### Share with Your Team
`BRAND_VOICE.md` becomes your single source of truth. Everyone (human or AI) uses the same profile.

---

## License

MIT

---

## Support

If you find this useful, consider buying me a coffee ☕

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow?style=flat&logo=buy-me-a-coffee)](https://buymeacoffee.com/mclty)
