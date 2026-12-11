# AI SEO Helper — version 1

Companion program for the book *AI SEO for the Rest of Us* by Stephen Vowell.
One-time buy, included in the price of the book ($9.99 Kindle).

## How to get the code

The code comes with the book *AI SEO for the Rest of Us*. Buy the
book and you are entitled to use the code — but you have to ask
for it: email Stephen at stephen@stephenv.net with your Amazon
order confirmation for the book — forward the order email, or
send a screenshot showing the title and the order number — and
he will send you the program. The book publishes January 2,
2027 — the code is available from then. You get the Python
program, and a ready-to-run Windows app as well if you do not
have Python. The code itself is not in this repository; this page
only describes the program.

## What it is

A small tool that reads one web page and tells you, in plain words:

- what is there now (title, meta description, keywords, headings, word count, links)
- what is missing or broken (no title, title too long, no description, no main heading, dead links, images without alt text, page too big)
- a suggested title (about 50–60 characters), meta description (about 150–160 characters) and keywords, made from the page's own words
- a draft social post for Facebook, X, Instagram, YouTube and LinkedIn, each shaped for that platform, all pointing back to the page

## Why a Python program, not a web page

A single HTML page running in a browser cannot fetch other people's
websites — browsers block that. A Python program can. So the tool is one
Python file, `seo.py`, using only the Python standard library. Nothing to
install beyond Python 3 itself. No accounts, no API keys, no paid services.

A buyer who does not have Python can still use the ready-to-run Windows
app, or the `--file` mode: save the page from their browser (File → Save
Page As), then run the tool on the saved file.

## How to run it

```bash
python3 seo.py https://example.com/some-page
```

That prints the report. Other ways:

```bash
# Check a page you saved from your browser
python3 seo.py --file saved-page.html --url https://example.com/some-page

# Skip checking the page's links (faster)
python3 seo.py https://example.com/page --no-link-check

# Save the report as a text file and as a readable web page
python3 seo.py https://example.com/page --save report.md --html report.html
```

## The one rule

**This tool never changes your website.** It only reads and suggests.
There is no "apply" button and no step that writes to your site. You read
the suggestions, change the ones that sound wrong, and put them on the
page yourself. It also never posts to social media — the drafts are for
you to post.

It also never promises a ranking. No tool can. A good page still needs a
good page.

## How the suggestions are made

- **Title:** if your page already has a title of a good length (30–60
  characters), the tool tells you to keep it. Otherwise it uses your main
  heading (H1), or the first words of the page, cut to fit.
- **Description:** if you already have one of a good length (70–160
  characters), keep it. Otherwise it uses the first full paragraph,
  whole sentences only, so it never ends mid-sentence.
- **Keywords:** the words and phrases the page itself uses most, with
  heading words counted double. No invented keywords.
- **Social posts:** written from the suggested title and description,
  with the page address. X posts are kept under 280 characters.

## The program files

The program files come with the code — email Stephen to request them
after buying the book (see "How to get the code" above). They are:

- `seo.py` — the whole tool, one file, standard library only
- `AI-SEO-Helper.exe` — the ready-to-run Windows app, for buyers
  without Python
- `README.md` — the full instructions for the program
- `TEST-LOG.md` — what it was tested on and what came out
- the saved test reports from the book

## What v1 does NOT do yet

- It does not read PDF pages (the book pages on stephenv.net are PDFs).
- It checks only the first 20 links on a page.
- It has no weekly report and does not read Analytics — that is a later
  version, after the book's Chapter 8 is written around what it really does.
- It cannot tell a decorative image from a missing alt text, and some
  servers refuse to answer a link check — those are reported as "could not
  check", not as dead.
- The single-word keywords can still pick up repeated but unhelpful words.
  The heading phrases are the reliable part.
