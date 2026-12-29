<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference) and (max-width: 620px), (prefers-reduced-motion: no-preference) and (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiaui/main/assets/knot-mobile.webp">
    <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiaui/main/assets/knot.webp">
    <source media="(max-width: 620px), (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiaui/main/assets/knot-mobile-still.webp">
    <img width="100%" src="./assets/knot-still.webp" alt="GoetiaUI by Dev.Goetia">
  </picture>
</p>

<p align="center">
  <strong>Choose the details before the design changes.</strong><br>
  Compare five examples, then check the result on a phone and desktop.
</p>

<p align="center">
  <a href="#install"><img width="124" src="./assets/install.png" alt="Install GoetiaUI"></a>
  <a href="./SKILL.md"><img width="124" src="./assets/read.png" alt="Read skill instructions"></a>
</p>

## Choose a website detail

GoetiaUI shows these five pictures before design work and waits for your choice. Pick one number, combine several, or say **none**. You can also include your selection in the request.

![1. Morphing menu, 2. Glowing edge, 3. Minimal bento grid, 4. Revealing footer, 5. Stacking panels](assets/website-details.webp)

Open [website-details.html](./website-details.html) from your local copy. Tap a picture or focus it and press Enter to play the effect. With reduced motion enabled, the previews stay still.

## Glowing edge

<a href="./glowing-edge.html"><img width="100%" src="./assets/glowing-edge.webp" alt="A soft green curve blends the northern lights into the next section of a page"></a>

Open [glowing-edge.html](./glowing-edge.html) from your local copy. Toggle **Show effect** to compare the straight and curved edges. Adjust the curve, glow and tint, then choose **Copy CSS**. The example uses an AI-generated landscape and runs offline.

Add `class="glowing-edge"` to the section immediately after your image. Set `--surface` to its background color and `--tint` to a color from the photo. The effect uses CSS alone.

For navigation, cards and scrolling, see the [five website details](./SKILL.md#website-details).

## Cancel a booking and try again

A customer books a time, cancels, then tries again. Check whether the selected date survives, focus returns to the right control and the layout still works in Arabic.

GoetiaUI lists the steps to reproduce each issue, the affected layout and a small design correction.

## Install

Run the Git command for your assistant once. Open a fresh session in your project and try the prompt. If the skill is already installed, skip the clone.

### Codex

```sh
git clone https://github.com/GoetiaWW/goetiaui.git "$HOME/.agents/skills/goetiaui"
```

```text
$goetiaui Show me the five pictures for my booking page.
Wait for my choice before changing the design.
```

### Claude Code

```sh
git clone https://github.com/GoetiaWW/goetiaui.git "$HOME/.claude/skills/goetiaui"
```

```text
/goetiaui Show me the five pictures for my booking page.
Wait for my choice before changing the design.
```

### Other assistants

Provide [SKILL.md](./SKILL.md) as instructions with the relevant project context. Share only sanitized examples. For a circular theme transition, include [reveal.html](./reveal.html). Test with reduced motion both on and off.

<p align="center"><img src="./assets/thread.png" width="460" alt=""></p>

<p align="center">
  <a href="https://github.com/GoetiaWW/goetialist">Goetia&nbsp;List</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiamode">GoetiaMode</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiasec">GoetiaSec</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiaspeed">GoetiaSpeed</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-preflight">Goetia&nbsp;Preflight</a><br>
  <strong>GoetiaUI</strong> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-ux">Goetia&nbsp;UX</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapixel">Goetia&nbsp;Pixel</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapill">Goetia&nbsp;Pill</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiacut">GoetiaCut</a>
</p>
