# From concept to build

The concept was agreed with the changes below. This page records what was decided after
review and where the built site (in [`public/`](../../public/)) departs from the board.

## Decisions after review

- **Purpose.** The site serves both Faiza's personal brand and bookings for mentoring,
  speaking and workshops.
- **Domain.** The site lives at **blueprinttobold.com**, the domain shown in the mock-up.
  (faizamgua.com was the working plan until blueprinttobold.com was bought.)
- **Photos.** The build uses the two photos from the PDF for now. Higher-resolution
  photos will replace them later.
- **Contact details.** Email [faiza.mgua@outlook.com](mailto:faiza.mgua@outlook.com) and
  LinkedIn [linkedin.com/in/faizamgua](https://www.linkedin.com/in/faizamgua), in the
  *Get in touch* section.
- **The lens shift.** The *Shift the lens* idea was kept, but the menu-bar switch alone
  was easy to miss. Instead, her line *"You don't have to burn it all down. Just shift the
  lens."* became the moment the shift happens, so every visitor sees it by scrolling.
- **The lens shift is for the landing page only.** It is the home page's signature
  moment. Every other page is in the Bold lens from the start: drafting paper with the
  faint ink grid behind it, and the rest of the palette (ink, blue, green, the pale
  `paper-2`) for bands, rooms and highlights. Other pages have no Blueprint opening, no
  pinned quote and no scroll-driven shift.

## Where the site differs from the board

### The lens shift

| Concept | Built site |
| --- | --- |
| Each section starts as blueprint and turns bold as it scrolls into view (*Drawn, then built*). | The page opens in Blueprint and shifts to Bold **once**. At the *Shift* section, the quote sits on a pinned stage and a circular lens opens over it as you scroll, revealing the Bold version underneath. On desktop the lens follows the pointer. Everything below the quote is Bold. |
| The menu-bar switch is the main way to see the shift. | The switch stays in the menu bar as a secondary control, for flipping back and forth at any time. |
| Visitors who turn off motion see the finished page. | Same principle: with reduced motion, the quote is a plain section and lens changes are instant. |

### Sections

The board planned eight sections on one page. The first build had eleven, and read as one
headline after another, so the landing page was cut to six short sections. The full story
and the reflection tool moved to pages of their own.

**Landing page** (`/`)

| Section | From the board |
| --- | --- |
| 1. Hero | 01 Hero, with 02 Statement's line under the headline instead of a blue band |
| 2. Story | 04 The Story as five one-line steps (the fifth is her work today), and 05 Lessons as one closing line, with a link to the full story |
| 3. Shift | New: the lens-shift quote |
| 4. Framework | 03 The B.O.L.D Framework |
| 5. Work with me | New: opens on 06 Still in it's quote and photo, then Mentoring, Speaking and Workshops, with *Start a conversation* (from *Next* on the board, brought forward for bookings) and a link to the next-move tool |
| 6. Get in touch | Part of 08 Footer |

Only the hero headline and the lens quote are set at display size; section titles are
smaller, so the page reads as a page.

**The story** (`/story/`): her full essay from the PDF in five chapters, *What architecture
gave me*, the three lessons, and her closing questions, with links to the next-move tool
and *Work with me*.

**Your next move** (`/next-move/`): 07 Your next move, as its own page.

### Other changes

- **Your next move.** Three fields instead of two: the move you've been afraid to make, a
  skill you're sitting on, and one small step for the next 7 days. The answers fill a
  *My B.O.L.D blueprint* card that visitors can copy. Answers are saved only in the
  visitor's own browser.
- **Learn Out Loud.** No newsletter sign-up yet. The contact section says a journal and
  newsletter are on the way.
- **Statement band.** The bold phrase *I brought it with me* changes weight with the lens,
  rather than thickening on scroll.
- **Build and hosting.** Plain HTML, CSS and JavaScript with no build step, instead of
  Astro and Markdown. It is hosted on Cloudflare (a Worker serving the `public/`
  folder), instead of GitHub Pages or Netlify. Deployment steps are in the
  [main README](../../README.md).

## Still open

- Higher-resolution photos, then a new share image
- Faiza's review of the draft copy: the *Ask yourself* questions, the *Work with me*
  descriptions and the three photo notes in the hero. The drafts stand for now; more
  from Faiza is to follow.
- The *Next* pages from the board: a page per framework move, Learn Out Loud, and
  booking. See [Next pages](08-next-pages.md) for what the PDF already gives them and
  what's still needed from Faiza.

---

Previous: [A-05 · Pages and build](06-pages-and-build.md) · Next: [Next pages](08-next-pages.md)
