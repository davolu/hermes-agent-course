# Hermes Agent Full Course for Beginners: companion files

Everything you need to follow along with the video. All demo data is made up.

Official project: https://github.com/NousResearch/hermes-agent (MIT licence, by Nous Research)

## What is in this repo

| Path | What it is |
|---|---|
| `skills/weekly-cafe-sales-report/SKILL.md` | The skill Hermes wrote by itself in section 4 (weekly cafe sales report) |
| `skills/invoice-summary/SKILL.md` | The invoice skill from the previous course, loaded into Hermes in section 6 |
| `demo/sales_week_nov16.csv`, `demo/sales_week_nov23.csv` | Two weeks of made-up cafe sales |
| `demo/invoice.pdf` | A made-up sample invoice |
| `demo/reports/` | The two reports Hermes produced in the video |
| `docker/docker-compose.excerpt.yml` | The compose service shown in section 8 (trimmed from the official repo) |

## Commands from the video

```bash
# 2. Install, then pick a model
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
hermes model          # choose a provider/model (the free Nous tier works with no key)
hermes                # start chatting

# 3. Tools
hermes tools          # switch tools on or off

# 4. Skills
hermes skills list
#   ask: "Save this method as a skill"  ->  Hermes writes ~/.hermes/skills/<name>/SKILL.md

# 6. Load an Agent Skills folder
cp -r invoice-summary ~/.hermes/skills/
hermes skills list
#   inside Hermes:  /invoice-summary demo/invoice.pdf

# 7. Scheduled report
hermes gateway setup      # choose where results are delivered
hermes gateway run        # keep this running so the scheduler can fire
hermes cron status
hermes send --to ntfy "hello"            # quick delivery test, no AI involved
hermes cron create '0 8 * * *' \
  'Use the weekly-cafe-sales-report skill on the newest week in demo/, then reply with only the one-line summary and the two tips.' \
  --name daily-cafe-report --deliver ntfy \
  --skill weekly-cafe-sales-report --timezone Africa/Lagos
hermes cron list
hermes cron run <job-id>

# 8. Safety
hermes config set approvals.mode manual   # ask before every dangerous command
hermes config set approvals.mode smart    # default: low-risk commands run, risky ones ask
```

## Notes

* In the video I used Hermes's free Nous tier because my Google AI Studio request returned a server error on the day of recording.
* Telegram needs a bot token from BotFather, so for the delivery demo I used ntfy, which needs no account. The video explains the swap.
* Never commit `~/.hermes/.env`. It holds your API keys.
