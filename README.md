# Vinyl Collector Skill

An AI skill that turns Claude (or any AI assistant) into a careful vinyl record expert. It helps collectors and buyers:

- **Find a record**: pin down the exact pressing, then search local shops, official stores and the used market
- **Identify a pressing** from runout/matrix codes, labels, catalogue numbers and sleeve details
- **Spot counterfeits and bootlegs**
- **Grade condition** on the Goldmine scale, with media and sleeve graded separately
- **Value records** from recent sold prices, not asking prices
- **Care, clean and store** records (including advice for hot climates)
- **Set up a turntable** and know when a stylus needs replacing
- **Buy smarter** with used and new buying checklists
- **Catalogue a collection**

The skill is strict about accuracy. It won't invent runout codes, prices or stock, it checks live sources for anything that changes, and it ends every analysis with a confidence score and caveats.

## Install

### Claude (claude.ai / desktop / mobile)
1. Download this repo as a ZIP, or zip just the `vinyl-collector` folder.
2. Upload it as a custom skill in Claude's settings (skills must be enabled for your account).
3. Ask anything about vinyl. The skill loads automatically.

### Claude Code
```bash
git clone https://github.com/dv-18/vinyl-collector-skill.git
cp -r vinyl-collector-skill/vinyl-collector ~/.claude/skills/
```

### ChatGPT (Custom GPT)
Everything for building a Custom GPT is in [`custom-gpt/`](custom-gpt/): instructions, knowledge file, logo and a step-by-step [setup guide](custom-gpt/SETUP.md).

### Gemini and other assistants
Copy the contents of [`vinyl-collector/SKILL.md`](vinyl-collector/SKILL.md) (everything below the `---` header) into a Custom GPT, Gem, project instructions or system prompt.

## Example prompts

- "Where can I find an original pressing of Kind of Blue in good condition?"
- "Side A runout reads [code], side B reads [code], label is red with "Made in UK". Which pressing is this?"
- "Grade this record from these photos. Plays with light crackle on track 2."
- "Is this sealed 'first pressing' on a marketplace likely real?"
- "How should I store 500 LPs in a flat with no air conditioning in summer?"

## Structure

```
vinyl-collector/
└── SKILL.md   # the skill: frontmatter + instructions
custom-gpt/    # ChatGPT Custom GPT: instructions, knowledge, logo, setup
```

## Contributing

Corrections from collectors are welcome, especially grading nuances, regional pressing identifiers and counterfeit tells. Open an issue or a pull request.

## About

Maintained by [vinyl.ae](https://vinyl.ae), an online vinyl record store in the UAE.

## License

MIT
