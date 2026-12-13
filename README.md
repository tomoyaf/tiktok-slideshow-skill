# TikTok slideshow skill: plan slideshows that bring users to your app

A free, open-source agent skill for Claude Code, Codex, Cursor, Gemini CLI and any agent that reads `SKILL.md`. Ask
your agent for TikTok or Instagram slideshows for your app and it plans them the way the slideshows that grew are made:
the hook, every slide's words, where the app goes, the picture brief and the caption.

The rules come from a study of **131 TikTok and Instagram slideshows that grew**, in English, Japanese, Korean,
Brazilian Portuguese and Spanish, each account's hit set against its own flop:
[slidenaut.com/study](https://slidenaut.com/study?utm_source=skill).

- **The post decides, not the template.** 20 of 27 accounts whose hit got 5x their own flop used the same format for
  both. So the skill plans many posts, each with a new hook, and reads their numbers.
- **The app never goes on slide 1.** 0 of 17 app posts over 50K likes did it. The skill names the app once, in the
  middle.
- **Slide 1:** one or two lines, centred near half height (the median of all 131), at TikTok's own text size.
- **2 to 6 slides, real photos, one item a slide in lists, the chat app of the country** (LINE in Japan, WhatsApp in
  dark mode for Portuguese and Spanish).

## Try a script in your browser

[Make a TikTok slideshow or Instagram carousel](https://slidenaut.com/carousel-maker?utm_source=skill#script)
without signing up. Copy these lines, paste them into the script box, and choose **Replace slides**.

```text
My desk was tidy. I still couldn't get started.
I kept opening yesterday's 23 tabs.
Now I leave one sentence unfinished at the end of the day.
Tomorrow I know exactly where to start.
```

Choose a look, add your own photos or use the samples, then select **Make the slideshow**.
Save a single JPEG or the whole zip for free. The maker accepts up to 10 lines of 160 characters each.

## Install

Any agent ([skills.sh](https://skills.sh)):

```sh
npx skills add tomoyaf/tiktok-slideshow-skill
```

Claude Code, as a plugin:

```text
/plugin marketplace add tomoyaf/tiktok-slideshow-skill
/plugin install tiktok-slideshows@tiktok-slideshow-skill
```

Claude Code, by hand: copy `skills/tiktok-slideshows` to `~/.claude/skills/` (or `.claude/skills/` in a project).

Gemini CLI: `gemini extensions install https://github.com/tomoyaf/tiktok-slideshow-skill`

Codex, Cursor and others: `npx skills add tomoyaf/tiktok-slideshow-skill -a codex` (or `-a cursor`), or copy
`skills/tiktok-slideshows` to the agent's skills folder.

## Use

> Plan 3 TikTok slideshows for my app. It's a budgeting app for students.

> Write 10 hooks for a slideshow about my language app, then pick the best 3.

> Turn this tip list into a 5-slide TikTok slideshow with the app in tip 3.

The agent reads your repository or asks a few questions about the app, picks recipes, writes the hooks and slides, and
gives you a slide plan and a block of text ready to paste into the maker.

## What's inside

| File | What |
|---|---|
| [`SKILL.md`](skills/tiktok-slideshows/SKILL.md) | The workflow: the app, recipes, hooks, slides, pictures, caption, the post-and-read loop |
| [`references/recipes.md`](skills/tiktok-slideshows/references/recipes.md) | Eight recipes slide by slide: tips, transform, chat, story, one-item-a-slide list, quiz, timeline, tier list |
| [`references/hooks.md`](skills/tiktok-slideshows/references/hooks.md) | 13 hook shapes with examples, and what separated hits from flops on the same account |
| [`references/pictures.md`](skills/tiktok-slideshows/references/pictures.md) | Real photos first; an AI picture brief when real ones are missing; sizes |
| [`references/study.md`](skills/tiktok-slideshows/references/study.md) | The study's numbers, with links to the posts |

## Render, post and read views back

The skill plans for free. To have the slides drawn as 1080x1920 and 1080x1350 JPEGs in these formats, posted to your own
TikTok and Instagram now or on a schedule, and each post's views read back so your agent writes the next hooks from
what held, use [Slidenaut](https://slidenaut.com/?utm_source=skill) from the same agent (7-day free trial, 25
languages):

```sh
claude mcp add --transport http slidenaut https://slidenaut.com/mcp
```


## Check a slide by hand

The free [TikTok slideshow safe zone checker](https://slidenaut.com/tiktok-safe-zone?utm_source=skill) shows what TikTok's buttons and caption cover on a slide (9:16 and Instagram 4:5). No sign-up, and the pictures stay in your browser.

## License

MIT. Made by [Slidenaut](https://slidenaut.com/?utm_source=skill) (Fluxenic Inc.). Issues and pull requests welcome.
