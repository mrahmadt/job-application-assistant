# Job Application Assistant

Use **Claude or Codex** to find jobs and apply for the ones you choose. Give it your résumé once. For each match, you get the job link, the description, and a short explanation of why it fits. **Nothing is sent to an employer until you say “Apply” for that job.**

When you say yes, the assistant makes a résumé for that opening, attaches it to the employer's form, and submits the application through the browser. It keeps your original résumé and a copy of the one it sent.

![SQL and Excel appear in both the résumé and the data analyst posting. When you say “Apply,” the assistant highlights that experience and submits the application.](docs/images/11-data-analyst-match.png)

## 1. Add the skill

Choose the app you use. You only need one.

### Claude

1. [Download the skill ZIP](https://raw.githubusercontent.com/mrahmadt/job-application-assistant/main/job-application-assistant.zip). Leave it zipped.
2. In Claude, open [Customize → Skills](https://claude.ai/customize/skills). Choose **+ → Create skill → Upload a skill**.
3. Select `job-application-assistant.zip` and turn the skill on. If you don't see Skills, check that **Create and edit files** is on in Settings.

**Using Claude Code instead?** Unzip the same download and copy the `job-application-assistant` folder into `~/.claude/skills/` (your personal skills folder). Start Claude Code and type `/job-application-assistant`.

### Codex

Paste this into **Codex**:

```text
$skill-installer Install the job-application-assistant skill from https://github.com/mrahmadt/job-application-assistant/tree/main/job-application-assistant
```

Then type `$job-application-assistant` in a new Codex chat. If the installer isn't available, unzip the [same download](https://raw.githubusercontent.com/mrahmadt/job-application-assistant/main/job-application-assistant.zip) and copy the `job-application-assistant` folder into `~/.agents/skills/`. Restart Codex if it doesn't appear.

## 2. Start your first search

Attach your résumé as a **PDF or Word file (`.docx`)**. If you're using a folder on your computer, put the file in a private folder, open that folder in Claude or Codex, and tell it the filename. Keep your résumé out of the downloaded skill folder and off GitHub.

Try this. Change the role, location, and websites to suit you:

> Use Job Application Assistant. My résumé is `Resume.pdf`. Find office jobs near Leeds where I can work on site two days a week. Check employers’ careers pages and any listings you can check on Indeed. Send me the links and tell me why each job fits.

You can ask for **one search** or say **“Check these sites every three days.”** The assistant will tell you whether it could set up the repeat search. If your app can't run scheduled tasks, come back and say “Find new jobs.” A scheduled search finds jobs; it doesn't apply for them.

## 3. Pick a job

Here's a fictional example:

> **Office Coordinator · North Street Library · Leeds**
>
> **The job:** Book rooms, welcome visitors, and keep the team calendar up to date. Two days a week on site.
>
> **Why it fits:** You managed bookings at a community centre. The posting also asks for spreadsheet experience, which I couldn't find on your résumé.
>
> Would you like me to apply?

A real match includes the link to the posting. You can ask to read the full saved description before deciding.

| What you say | What happens |
| --- | --- |
| “Apply to the library job.” | It creates a new résumé that highlights your booking experience. It opens the form, asks you about anything it doesn't know, attaches the file, and sends the application. |
| “Skip the library job.” | It records your choice and won't suggest that opening again, even if it appears on another site. |
| “Show me the full description.” | You can read it and decide later. |

### When the form needs you

If the form asks for your expected pay, you can say **“£30,000 for this job only.”** For an answer that stays the same, such as a portfolio link, the assistant can use it again. It won't guess an optional personal answer, such as disability status, or remember it for later without your say-so.

To check browser access, ask **“Can you open this job link in a browser I can use?”** If your assistant can only read links, it can still prepare your résumé and give you the file and application link. With browser access it can fill the form. Some sites, including LinkedIn and Indeed, require you to do certain steps yourself. The assistant tells you which step and which file to use. If the same opening is available on the employer's own site, it can help you apply there.

**How do I know it went through?** An uploaded file is not a receipt. The assistant looks for a confirmation, such as “Application received.” If the page closes without one, it reports **unconfirmed** and doesn't send a second copy.

## 4. Get your files back

Use the same private folder when you come back. Try:

- **“Show me the résumé you sent to North Street Library and the job description I applied for.”**
- “Which applications were confirmed? Which still need me?”
- “Forget my pay preference.”
- “Use this new résumé for future applications.”
- “Pause my job search.” The assistant should tell you whether the repeat search actually stopped.

If your chat only keeps files for a short time, ask **“Give me my job folder to download.”** Save the whole folder: your original résumé, tailored copies, job descriptions, saved answers and application history. Give it back to the assistant in your next chat. If you already use a private folder on your computer, just reopen it.

[Claude skills help](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Codex skills help](https://developers.openai.com/codex/skills) · [MIT license](LICENSE)
