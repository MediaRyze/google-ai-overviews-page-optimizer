# Google AI Overviews Optimizer

Five skills for the questions your customers ask and the AI Overviews that Google shows for some of them. Your AI assistant suggests searches to look up and keeps a dated log of what you saw. It checks if a page answers a question, compares it with the pages linked in an overview, and drafts a short answer from facts you confirm. It also reads Search Console for searches with steady impressions and fewer clicks.

"Optimizer" is about your own pages: the skills suggest clear answers, correct facts and a good structure. When an overview appears, and which pages it links to, is decided by Google. Nothing you change on a page can promise a link.

This plugin is independent of Google. Google does not make, sponsor or endorse it.

## How to start

1. Install the plugin.
2. Give the assistant your data:
   - **From files:** export two reports from Search Console, the Performance report and the generative AI performance report. For one page you can also paste its text. This way needs no connector.
   - **Live:** set up an MCP connector for Google Search Console in the settings of your AI app.
3. Ask a question from the list below. The skill tells you if something is missing.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Make a list of searches where I should look for an AI Overview."
- "Does this page answer the question, and are the facts correct?"
- "Draft a short answer for the top of this page."
- "What do the pages linked in this AI Overview cover that mine does not?"
- "I have the same impressions but fewer clicks. Could AI Overviews be a reason?"

## Skills

| Skill | Ask for | Result |
|---|---|---|
| `ai-overviews-search-log` | "Which searches show an AI Overview?" | A list of up to 20 searches to look up, and a table with dates of what you saw |
| `ai-overviews-page-check` | "Check this page for one question" | If Google can show the page with a snippet, and which points to correct |
| `ai-overviews-short-answer` | "Draft an answer from my facts" | A short answer with supporting sections, next to the old text |
| `ai-overviews-linked-pages` | "Compare my page with the linked pages" | The gaps that are real, and nothing copied |
| `ai-overviews-click-change` | "Why do I get fewer clicks?" | Searches with fewer clicks, other reasons, and what the data cannot show |

## What data each skill uses

| Skill | Data |
|---|---|
| `ai-overviews-search-log` | Google Search Console, and the overview text and links you see in Google |
| `ai-overviews-page-check` | Google Search Console and the text of your page |
| `ai-overviews-short-answer` | The text of your page and facts you confirm |
| `ai-overviews-linked-pages` | The text of your page, and the overview text and links you see in Google |
| `ai-overviews-click-change` | Google Search Console |

## What it cannot do

- **Prove a cause.** The data does not show that an overview led to fewer clicks.
- **Separate AI Overviews from AI Mode.** Search Console has one report for both, and this report does not name the searches.
- **Search Google for you.** You look up the searches and paste the result. The exception is a connected tool that returns search results.
- **Watch searches in the background.** A check runs only when you ask for it.

## Stay in control

The plugin consists of text instructions. There is no connector in it, no script and no hook. The connector you set up decides what the assistant can read or change.

Four of the skills only read. `ai-overviews-short-answer` can save a text, but only if your connector can edit the page. You see the old and the new text first, and nothing is saved without your yes. This is an instruction and not a technical lock. Check the permissions of your connector, and connect only what you need.

## If something does not work

- **A page does not open:** copy its text into the chat.
- **Search Console has no generative AI report:** the site may have too few impressions in these features, or the setting "Search generative AI" may exclude it.
- **Numbers seem too low:** Search Console is two to three days behind, leaves out some rare searches and shortens long lists.
- **Two checks do not match:** a check shows one moment, one country and one device. Compare it only with a check that has the same setup.

## Privacy and support

The plugin does not collect or keep any data. Details are in [PRIVACY.md](PRIVACY.md). Questions and problems are welcome in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
