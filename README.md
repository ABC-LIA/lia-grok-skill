# LIA: the lia-workflow skill for Grok

LIA (Legal Intel AI) is a professional application for legal, forensic, medico-legal and evidentiary work. This repository holds its Grok skill, `lia-workflow`. The skill tells Grok when to use LIA and how to work with the LIA connector. The LIA method itself is not in this repository. It runs on the LIA server, which fetches official legal texts and returns a short receipt id for each fetch, so the method stays current without you reinstalling anything.

Using LIA needs a LIA licence. Get one at [legalintel.ai](https://legalintel.ai). Your licence key arrives by email with the full setup steps.

Every output is a draft for review by a qualified practitioner. Not legal advice.

## What's in this repository

```
skills/lia-workflow/SKILL.md   the lia-workflow skill, thin setup version 0.1.4
README.md                      this setup guide
LICENSE                        terms for this repository
```

## What you need

- A LIA licence key, from [legalintel.ai](https://legalintel.ai).
- A Grok account. On the free Grok plan you add LIA to each legal chat yourself (see "Free Grok plan" below).
- About five minutes to connect LIA and add the skill.

Never paste your licence key into a chat. Enter it only in the connector's key field.

## 1. Add the LIA connector in Grok

1. In Grok, open **Connect Apps**, then choose **Add MCP Server**.
2. Name: `LIA`
3. Server URL: the LIA server URL shown in your licence email.
4. Add an HTTP header:
   - Key: `Authorization`
   - Value: the word `Bearer`, one space, then your licence key, all on one line. Enter it from your licence email; never type it into a chat.
5. Press **Add MCP**.

On Grok Business or Enterprise, an admin may have to add a custom connector first.

## 2. Add the skill

**From this repository.** Open `skills/lia-workflow/SKILL.md` and copy its whole contents, including the three lines at the top between the `---` markers.

**In Grok.** Open **Skills**, then **New Skill**, and fill in:

- Name: `lia-workflow`
- Description: `Use only when law is the subject: what the law, a statute, a case, a court rule, a limitation period or an evidence rule says or requires; analysing legal, forensic or expert evidence for a matter; drafting or reviewing legal documents. Medico-legal means the law of medical practice, medical negligence or medical evidence, not any medical situation. Not for theology, Catholic doctrine, Church teaching, Aquinas, philosophy or the morality of an act, even when a doctor, lawyer, court or crime is mentioned, unless the user asks what the law says.`
- Instructions: paste the skill text you copied.

Keep the first lines of the skill text, including the three lines at the top between the `---` markers. The description there tells Grok to use this skill only when law is the subject, and not for theology, Church teaching, Aquinas, philosophy or the morality of an act unless you ask what the law says.

## 3. Use it

- If you are on SuperGrok, switch Grok to Expert mode, then ask a legal question in a new chat. Expert mode needs SuperGrok; the free plan has Fast only.
- For legal questions, LIA opens each answer with an `Assumed Jurisdiction:` line and shows a short receipt id for each official text it fetched.
- In Grok voice, if it hears "Leah" instead of LIA, spell "L-I-A" or say "use the LIA connector".

### Free Grok plan

On the free Grok plan, start each legal chat by adding LIA: tap **+ > Connectors > LIA**, or **+ > Skills > lia-workflow**. Either one makes Grok use LIA. A plain chat without either goes to web search instead of LIA.

## 4. Optional: add your own legal-source connectors

LIA works on its own. If you want more sources, you can add the connectors below next to LIA. Each one uses your own account or your own key. LIA stays the method: results from these connectors are extra sources, not LIA's checked official text, and LIA says so in its answers.

To add one, go to grok.com/connectors, choose **New Connector**, then **Custom**, paste the server URL, and sign in or enter your key when asked.

| Connector | What it adds | Server URL | What you need |
|---|---|---|---|
| CourtListener (Free Law Project) | US federal and state case law, dockets, citation lookup | `https://mcp.courtlistener.com/` | Your own free CourtListener account. Sign in with it when asked. If the sign-in does not complete, add your own CourtListener API token as a header named `Authorization` with the value `Token` followed by a space and your token. The word is `Token`, not `Bearer`. |
| Legal Data Hunter | A search index of legislation and case law in many countries | `https://legaldatahunter.com/mcp` | Your own Legal Data Hunter account (sign in with GitHub or Google), or your own API key from Account > API Keys, added as a header named `Authorization` with the value `Bearer` followed by a space and your key. A free plan with usage limits exists. |
| GovInfo (US Government Publishing Office, public preview) | Federal Register, bills, regulations and more | `https://api.govinfo.gov/mcp` | Your own free api.data.gov key ([sign up](https://api.data.gov/signup/)), added as a header named `x-api-key` with your key as the value. |
| Firecrawl | Reading and searching web pages, for example court or agency pages | `https://mcp.firecrawl.dev/v2/mcp` | Nothing for the limited keyless version. For the full version, add your own Firecrawl API key as a header named `Authorization` with the value `Bearer` followed by a space and your key. Do not use any address that has a key inside it. |

Tips:

- On the free Grok plan, add LIA first in each legal chat, then add a companion if you want it in that chat. A question that names only a companion may send Grok to that connector and skip LIA.
- Plans and limits on these services belong to those services and can change.
- You can remove any of these connectors in grok.com/connectors at any time. They do not affect your LIA key.

## Disclaimer

Draft for review by a qualified practitioner. Not legal advice. LIA does not create a lawyer-client relationship. Check every authority against the official source before relying on it.

## Support

Questions about your licence or setup: use the support address in your licence email, or see [legalintel.ai](https://legalintel.ai).
