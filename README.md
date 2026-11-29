# Sandeep Chituprolu

Product Manager in Paris. I build working versions of the products I think about, because a prototype answers questions a spec cannot.

Most of what is here started as a real problem at home or at work, went through a small product process (who is it for, what does success look like, what are we not doing) and ended as something people use.

## Selected work

### [grocery-receipt-bot](https://github.com/lattamatic/grocery-receipt-bot)
Send a photo of a grocery receipt in Telegram; every line item lands in a shared Google Sheet. It started as a rebuild of a no-code workflow after its trial ended, then became a team of five AI agents (reader, auditor, categoriser, bookkeeper and a concierge that talks to the user), built one agent per pull request while it stayed live, fully traced, on free tiers.
**Read:** [product case study](https://github.com/lattamatic/grocery-receipt-bot/blob/main/docs/PRODUCT.md) on both versions: every decision and trade-off, and what testing changed, including the second model that made a correct reading worse.
`Python` `Telegram` `LangGraph` `Langfuse` `Gemini` `Qwen on Groq` `Google Sheets`

### [mobile-store-locator-ux-rebuild](https://github.com/lattamatic/mobile-store-locator-ux-rebuild)
A Product Owner case study and working prototype for a retail store locator where most traffic is mobile: problem statement, business context, KPIs and a rebuilt map-first flow.
`TypeScript` `Next.js`

### [school-finder-idf](https://github.com/lattamatic/school-finder-idf)
An interactive school finder for Île-de-France: map, results, social position index (IPS) and school catchment areas in one place.
`HTML` `Open data`

### [HydroHabit](https://github.com/lattamatic/HydroHabit)
An iOS hydration tracker whose reminders respect the user's day, with a one-tap demo mode so anyone can see a populated app immediately.
`Swift` `SwiftUI` `SwiftData`

### [sun-block-rally](https://github.com/lattamatic/sun-block-rally)
A small browser game, and a write-up of what I fixed when I came back to my first AI-assisted project. [Play it](https://lattamatic.github.io/sun-block-rally/).
`JavaScript`

## How I work

- **Start from the user's job, not the feature list.** Each project above names who it is for and what it deliberately leaves out.
- **Prototype early.** A no-code or throwaway version first, to test the habit before investing in the build.
- **Design the failure state.** When something cannot be perfect, make the error visible and recoverable.
- **Measure before changing.** Instrument first, so the next decision is a number to watch rather than an opinion.
- **Build with AI assistants, review like a tech lead.** Changes arrive as pull requests with their test status; I decide what ships.

## Find me

Paris, France
