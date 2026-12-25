---
name: rivermark
description: Create and change visual designs with Rivermark, an AI designer - ads, social posts, carousels, slides, posters, flyers, thumbnails, logos, brand boards, motion graphics. Use when the user wants something designed, redesigned, resized or animated, mentions a Rivermark project, or wants a Rivermark design in their files or code.
---

# Rivermark

Rivermark is an AI designer that works on an infinite canvas. The `rivermark` CLI connects you to
the user's projects: you can ask Rivermark for designs, look at what it made, view user's own manual
or AI edits (made by prompting the Rivermark agent), show your own material, and take the finished work
into files or code.

For tiny changes or close collaboration, the user may prefer to prompt Rivermark directly in the app,
which also has precise Figma- and Canva-like controls. What you bring is context: the user, their
company, the work around the design. Combine the two.

For design work, ask Rivermark with `edit` rather than writing the HTML yourself. It knows the canvas and
the project's conversation so far, and its design is what the user came for. You bring what it can't see:
what the user is after, and what is in their files. For content that should land exactly as it is, there is
`write` (see [Placing exact content](#placing-exact-content)).

## What a project looks like

A project has pages, and a page holds frames. A frame is one design: an ad, a poster, a slide. The project
reads as files:

- `canvas.json`: every page and frame, with names, positions and sizes, and the installed fonts. Start here.
- `<page>/<frame>.html`: a frame, as HTML and Tailwind.
- `<page>/<frame>.timeline.xml`: a frame's animation, if it has one.
- `images/<id>.png`: an image used in the designs. `render` shows it.

Every change makes a new version. `versions` lists them and says which one is current, `diff` compares them,
`files`, `read` and `render` take `--version` to look at an old one, and `restore` goes back to one (see
[Going back](#going-back)).

## A typical job

```bash
rivermark projects                                        # find the project
rivermark -p <projectId> info                             # its link, and the note agents keep on it
rivermark -p <projectId> read canvas.json                 # see what is on it
rivermark -p <projectId> render summer-sale/ad-1.html     # look at the frames that matter
rivermark -p <projectId> edit --instruction - -f logo.svg < brief.md
rivermark -p <projectId> render summer-sale/ad-2.html     # look at what came back
```

Then show the user the result, with the link `edit` printed.

## Keep a brand in one project

A project has room for all of a brand's work: the brand board on one page, and a page for each campaign or
kind of piece. Rivermark designs from the board and remembers what it has learned, so new work belongs where
the brand already is.

Look for the brand's project in `projects` first. If there is none, make it and set up the brand before
anything else:

```bash
rivermark create "Acme"
rivermark -p <projectId> edit -f logo.svg -f brand-guide.pdf \
  --instruction "Import https://acme.com as a brand board. Nothing else for now."
rivermark -p <projectId> set-meta "Acme's project: the brand on one page, a page per campaign."
```

Show the user the board and fix what's off before you build on it. After that, say in each brief which page
the work goes on, or ask for a new one. Skip the board when there is no brand, such as for a birthday card.

When the user wants work kept apart, or wants to try a direction without touching the original, copy the
project instead of setting up the brand again:

```bash
rivermark -p <projectId> duplicate "Acme rebrand"
```

The copy has every page, the brand, the version history and Rivermark's memory of the conversation. Later changes
to one don't reach the other. The project's note isn't copied, so give the copy its own.

For a clean start with just the brand, take the copy back to when the brand was set up and nothing else was made.
The original stays as it is:

```bash
rivermark -p <copyId> versions      # find the last version of the brand board, before other work
rivermark -p <copyId> restore 4
```

`render` the board there first: if the brand was improved later, bring those frames over with `read` and `write`.
Leaving a note on that version when the user approves the board makes it easy to find.

---

## Briefing Rivermark

Brief it the way you would brief a good designer: be generous with the context, and leave the design to
them. Rivermark hasn't seen your conversation with the user or their files, so tell it what matters from
both:

- what the piece is, where it will be used, and what it should achieve
- who it is for, and what they already know or care about
- the facts: names, dates, prices, the offer, the link
- what the user asked for, including any look, format or brand rules they gave
- the address of every public web page the work draws on: the page being launched, the product's site, an
  article. Include it even when you have read the page yourself or have its source code
- the real material: logo, photos, fonts, brand guide, documents
- for changes, which frames, and what should stay as it is

### Don't invent constraints

**This is what makes or breaks a brief.** Rivermark sees that the brief comes from you, but carries it out as
the user's request, so a guess that reads like a requirement is followed like one. "Clean and modern, max 3 colors, headline under 6
words, no gradients, CTA bottom right" sounds helpful, but if nobody asked for it, you have made the design
decisions yourself and left the designer a template to fill in. The result comes out generic.

Pass on the constraints that are real, and leave the rest open: layout, palette, type, wording, how many
words, what to avoid. If you have an idea worth sharing, share it as an idea: "one thought, use it only if
it helps: ...".

> **The user says:** "make some instagram ads for our summer sale. 30% off everything til aug 31, mostly
> for people who've bought from us before"
>
> **Boxed in:** "Create 3 Instagram ads, 1080x1350. Clean, modern, minimal. Warm palette (#FF6B35, #FFD166)
> on white, bold sans-serif. Headline max 6 words: 'Summer Savings Are Here'. Product photo right, '30% OFF'
> badge top left, orange 'Shop Now' button at the bottom. Plenty of white space, no gradients."
>
> **Well briefed:** "We need Instagram ads for our summer sale: 30% off everything until August 31. They're
> mostly for people who have bought from us before, so they already know who we are. We sell camping gear.
> The sale page is https://northwindgoods.com/summer-sale, please read it first. The logo and photos of our
> three bestselling packs are attached."

Both are detailed. The second is detailed about the business, using what the user said and what is in their
files. The first is detailed about the design, and none of it came from the user.

### Good to know

- **Whose words.** Say which wishes and rules are the user's: quote them, or write "the user wants...".
  Rivermark gives the user's own words more weight than yours.
- **Copy.** Rivermark writes it. Wording you give is used as written, so give exact text where it is
  settled (a tagline, a price, a legal line), and otherwise say what the piece has to get across. When you
  attach a document, say whether it is the final text or background.
- **Files.** `-f` attaches a file and can be repeated: images, logos, fonts, PDFs, documents, zips. If you
  are in the user's repository, the logo, fonts and product facts are often there.
- **Web pages.** Give the full address and ask Rivermark to read it: "read https://acme.com/launch first, the
  posts are about it". It then works from the page's real look, wording, images and fonts instead of your
  summary. A page mentioned only as the link to send people to may go unread. It can't open localhost or
  pages behind a login, so attach screenshots of those.
- **Options.** With an open brief it usually makes a few different concepts side by side. Show them all to
  the user. If they want just one, say so.
- **Changes.** Describe the problem when you can ("the price gets lost") and let Rivermark find the fix. If
  the user asked for a specific fix, pass that on.
- **Follow-ups.** It remembers the conversation, so build on it instead of repeating the brief.
- **Questions.** It may ask one instead of designing. Answer with another `edit` from what you know, or ask
  the user when it is theirs to decide.

---

## Looking at the result

`render` the frames that changed and look at them before you show them to the user. Worth catching: a wrong
name, date or price, a claim nobody gave you, text that is cut off or too small, a missing image, a logo
that isn't the real one, or a piece that misses what the user asked for. Tell Rivermark what is wrong with
another `edit`. When it comes down to taste, let the user see it and decide.

### Showing it in the editor

`edit` and `write` print links that open the editor on the frames that changed. To link to anything else,
add `?focus=` to the project's link (`info` has it):

- a page: `?focus=summer-sale`
- a frame: `?focus=summer-sale/ad-1`
- several frames of one page: `?focus=summer-sale/ad-1,summer-sale/ad-2`

If the user already has the project open, `focus` brings a page or frames into view there and selects them:

```bash
rivermark -p <projectId> focus summer-sale/ad-1.html summer-sale/ad-2.html
```

It also prints the link, for when the project isn't open.

### Taking it into files or code

`render --scale 2 -o <file>` saves a frame as an image at double size, and `--time <ms>` picks a moment of
an animated one. `read` gives a frame's HTML with exact Tailwind values. When you build it into a codebase,
match how it looks, using that codebase's own components, tokens and conventions.

---

## Keeping notes

You can keep a note on the project and one on each version, so that you, or the next agent, can pick up
where you left off:

- **On the project**, what's what: the campaign, client or repository it belongs to, what each page is for,
  your own identifiers, where finished files go, what the user has settled on.
- **On a version**, what happened there: your session id, what the user said about it, whether they approved
  it, where it was used.

```bash
rivermark -p <projectId> set-meta                    # read the project's note
rivermark -p <projectId> set-meta - < notes.md       # replace it
rivermark -p <projectId> version 12 set-meta "User picked ad-2: 'love this one, lose the badge'. Session 4f1c."
```

Read the project's note when you start (`info` shows it, and `versions` shows the ones on versions), and
update it when something changes. Writing replaces the whole note, so carry over what still holds.

The notes are for agents: Rivermark doesn't see them, and the editor doesn't show them. Put what Rivermark
needs in the brief, and tell the user what they should know. Agents of everyone who shares the project can
read them, so leave out passwords and keys.

---

## Going back

`restore` takes the whole project to a version, exactly as it was then: designs, images, pages and their names,
fonts. Use it when the user wants to undo your work or start over. Version 0 is how the project started.

```bash
rivermark -p <projectId> versions      # find the version to go back to
rivermark -p <projectId> restore 12
```

Every version stays in the history, so you can restore a newer one the same way if the user changes their mind.
Rivermark's memory of the conversation goes back with the project, so put what it should still know in your next
brief. The project's note stays as it is: update it if it no longer holds.

**It takes back every page**, other campaigns' work included, so check in `versions` what came after. If there is
newer work to keep, bring back single frames instead: `read` each with `--version` and `write` it.

---

## Placing exact content

`write` puts content on the canvas as it is. Use it when there is nothing left to design:

- showing Rivermark an existing page, email or design, so it can work from the real thing
- a small exact change: a typo, a date, a price, a color the user named
- bringing back one frame from an earlier version
- moving or resizing frames
- when the user asks you to write or edit the HTML yourself

```bash
# An existing page, on a new page of the canvas
rivermark -p <projectId> write current-site/home.html -f home.html \
  --width 1440 --height 2400 --name "Current homepage" --new-page "Current site"

# A small change: read it, change it, write it back
rivermark -p <projectId> read summer-sale/ad-1.html > ad-1.html
rivermark -p <projectId> write summer-sale/ad-1.html -f ad-1.html --title "Correct the end date"
```

A frame is one HTML snippet, without `<html>`, `<head>` or `<body>`:

- Style with Tailwind classes that carry exact values (`bg-[#0f172a]`, `text-[48px]`), not `<style>`,
  `style=""` or theme names such as `bg-primary`.
- Give elements readable `id`s. They are the layer names the user sees.
- Fonts are Google Fonts, as `font-['Open_Sans']`, or ones already in the project.
- Images are `<img src="images/<id>.png">`. Import the file first: `write images/<id>.png -f <file>`.
- Whatever doesn't fit the frame's width and height is cut off. Scripts and embedded pages are refused.

`render` what you wrote, and look at any warnings the command prints.

`rename` and `rm` tidy up. Both take frames (`summer-sale/ad-1.html`) and whole pages (`summer-sale`); removing a
page removes everything on it.

---

## Commands

Run them as `npx rivermark ...`, or `rivermark ...` once installed. Start with `rivermark login`: it opens a
page in the browser where the user approves the connection, and waits until they have. Tell them so, and that
they can create a free account on that page if they don't have one yet. All but `login`, `logout`, `projects`
and `create` take `-p <projectId>`.

| Command                                                                          | What it does                                    |
| -------------------------------------------------------------------------------- | ----------------------------------------------- |
| `projects`                                                                       | List the user's projects                        |
| `create <name> [--team]`                                                         | Make an empty project, theirs or their team's   |
| `duplicate <name>`                                                               | Copy the whole project into a new one           |
| `info`                                                                           | The project's name, link, owner and note        |
| `edit --instruction <text or -> [-f <file>]...`                                  | Brief Rivermark. `-` reads the brief from stdin |
| `render <path> [-o file] [--scale s] [--time ms] [--version n]`                  | Save a picture of a frame                       |
| `focus <page or frame path>...`                                                  | Show a page or frames in the open editor        |
| `files [--version n]`                                                            | List the project's files                        |
| `read <path> [--version n]`                                                      | Print a file                                    |
| `versions [--limit n]`                                                           | The project's history, newest first             |
| `restore <n>`                                                                    | Take the whole project back to a version        |
| `diff [--stat] [--from n] [--to n] [paths...]`                                   | What changed between versions                   |
| `write <path> [-f file] [--width --height] [--x --y] [--name] [--new-page name]` | Place exact content, or move or rename a frame  |
| `rename <page or frame path> <name>`                                             | Give a page or frame a new name                 |
| `rm <page or frame path>...`                                                     | Delete frames, or pages with everything on them |
| `set-meta [text or -]`                                                           | Read or replace the project's note              |
| `version <n> set-meta [text or -]`                                               | Read or replace a version's note                |

`edit` runs until Rivermark has finished, so give it a long timeout. It prints what Rivermark said, what
changed, and links to it.

## When something goes wrong

- **The project is busy:** the user or Rivermark is working in it. Wait and try again.
- **An `edit` was cut off:** the work carries on without you. Check `versions` before sending it again, so
  it isn't done and paid for twice.
- **An `edit` changed nothing:** read what Rivermark said. It is usually a question.
- **Out of credits, export locked, or not in the plan:** only the user can fix this. Tell them what the
  message says.
