---
name: ai-bot-log-analysis
description: Reads web server or CDN access logs to see which AI crawlers and search bots visit, which pages they fetch, what status codes they get, and whether each visitor is a real bot or a fake using its name. Use when someone asks "is GPTBot crawling my site", "which AI bots hit my server", "check my server logs for AI crawlers", "are AI crawlers getting 403s", "verify a bot IP", "fake Googlebot", or wants evidence before changing robots.txt or firewall rules.
license: MIT
---

# AI Crawler Log Analysis: Which AI Bots Visit Your Site

Robots.txt says what you asked bots to do. Access logs show what they did. This skill pulls crawler activity out of logs, checks that each visitor is who it claims to be, and turns the result into a short table the owner can act on.

Logs contain IP addresses and sometimes user data. Ask the owner before copying logs anywhere, keep the work on their machine or server, and do not paste raw log lines with visitor IPs into reports.

## What to ask for

- Where the logs live: web server access logs, a CDN log export, or a hosting panel download.
- The log format. Combined log format is common, but CDNs often export JSON or CSV with different field names.
- A time window. Two to four weeks is enough to see crawl patterns without huge files. Rotated logs are often compressed (`access.log.1.gz`); read them with `zcat` or `zgrep` rather than unpacking copies.
- The list of tokens to look for. Build it from current vendor crawler documentation, not from an old blog list.

## Extract crawler lines

For a combined-format log, this counts status codes per bot token. It splits each line on double quotes, so it matches the token only in the user-agent field (field 6), not in a URL or referrer that happens to contain the bot name:

```bash
LOG=access.log
for bot in GPTBot OAI-SearchBot PerplexityBot Googlebot bingbot CCBot Applebot; do
  echo "== $bot"
  awk -F'"' -v bot="$bot" 'index($6, bot) { split($3, f, " "); print f[1] }' "$LOG" | sort | uniq -c | sort -rn
done
```

Then list the most-fetched paths for one bot, to see whether it reaches the pages that matter:

```bash
awk -F'"' -v bot="PerplexityBot" 'index($6, bot) { split($2, r, " "); print r[2] }' access.log | sort | uniq -c | sort -rn | head -30
```

Field positions differ between formats. Check one line by eye and adjust the fields before trusting the counts. Token matching is a substring match and case-sensitive: `Googlebot` also counts `Googlebot-Image`, and `Applebot` also counts `Applebot-Extended` if it ever appears. Split those out when the difference matters.

## Check the visitor is real

Anyone can put a bot name in a user-agent header. Scrapers often pretend to be well-known crawlers. Verify before drawing conclusions or writing allow rules.

1. **Reverse DNS, then forward DNS.** For bots whose vendor documents this method (Google and Bing do), look up the hostname of the IP, check it ends in the vendor's documented domain, then look up that hostname and confirm it returns the same IP.
2. **Published IP ranges.** Several AI and search vendors publish their crawler IP ranges as a JSON file linked from their crawler documentation. Check the IP against the current file, because ranges change.
3. **Neither available.** Treat the traffic as unverified. Report it as "claims to be X".

```bash
host 66.249.66.1
host crawl-66-249-66-1.googlebot.com
```

The IP above is an example. Use real IPs from the log.

## Read the results

Build one row per verified bot:

```text
Bot | Requests | 200 | 3xx | 403 | 404 | 429 | 5xx | Key pages fetched | Last seen
PerplexityBot | 412 | 380 | 10 | 0 | 22 | 0 | 0 | 7 of 10 | 2 days ago
GPTBot | 0 | - | - | - | - | - | - | 0 of 10 | never
```

What the patterns usually mean:

- **Many 403 or 429.** A firewall, CDN bot rule or rate limit is blocking a bot that robots.txt allows. Find the rule before anything else.
- **Zero requests from a bot that robots.txt allows.** It may not have found the site yet, or the CDN blocks it before it reaches the server log. Check CDN logs too.
- **Bot fetches robots.txt only.** It read a rule that blocks it. Recheck the groups in robots.txt.
- **Many 404s.** The bot follows old links. Add redirects for pages that moved.
- **Key pages never fetched.** They may be missing from the sitemap or have no internal links.
- **Heavy load from one bot.** Rate limiting is reasonable. Ask the owner whether to slow it or block it, and explain that blocking a search crawler removes the site from that engine's answers.

## Hand over

Give the owner the table, the three most important findings, and the exact rule or setting behind each block. Propose changes, such as a firewall exception for a verified IP range, but do not apply them without the owner's OK. Suggest repeating the check two weeks after any change.
