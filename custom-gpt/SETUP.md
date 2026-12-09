# Custom GPT setup

Build it at https://chatgpt.com/gpts/editor (needs a paid ChatGPT plan to create and publish). Use the **Configure** tab.

| Field | Value |
|---|---|
| Logo | Upload `logo.png` |
| Name | Vinyl Collector |
| Description | Find records, identify pressings from runout codes, grade condition, check real sold prices, spot fakes, and care for your collection. |
| Instructions | Paste the full contents of `instructions.md` |
| Knowledge | Upload `vinyl-collector-SKILL.md` |

**Conversation starters**

1. Where can I find an original pressing of this album near me?
2. Here's my runout code and label. Which pressing is this?
3. Grade this record from my photos
4. Is this "rare first pressing" listing likely real?

**Capabilities**

- Web Search: **on** (needed for finding records, prices and availability)
- Code Interpreter & Data Analysis: **on** (for cataloguing collections and spreadsheets)
- Image Generation: off
- Canvas: optional

**Actions:** none.

**Publish:** Share → "GPT Store", category **Lifestyle** (or Research & Analysis). Add a builder profile with a verified website (vinyl.ae, via a DNS TXT record) so the GPT shows "By vinyl.ae". Use **Anyone with the link** if you'd rather test before listing it in the Store.
