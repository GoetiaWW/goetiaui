<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference) and (max-width: 620px), (prefers-reduced-motion: no-preference) and (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiaui/main/assets/knot-mobile.webp">
    <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiaui/main/assets/knot.webp">
    <source media="(max-width: 620px), (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiaui/main/assets/knot-mobile-still.webp">
    <img width="100%" src="./assets/knot-still.webp" alt="GoetiaUI by Dev.Goetia">
  </picture>
</p>

<p align="center">
  <strong>Follow one task across screens and languages.</strong><br>
  Check layout, focus and recovery with a keyboard, a mouse or a touch screen.
</p>

<p align="center">
  <a href="#install"><img width="124" src="./assets/install.png" alt="Install GoetiaUI"></a>
  <a href="./SKILL.md"><img width="124" src="./assets/read.png" alt="Read skill instructions"></a>
</p>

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
$goetiaui Review the booking flow at 320px and 1440px in English and Arabic.
Try a double tap, cancel and retry. Report issues without editing.
```

### Claude Code

```sh
git clone https://github.com/GoetiaWW/goetiaui.git "$HOME/.claude/skills/goetiaui"
```

```text
/goetiaui Review the booking flow at 320px and 1440px in English and Arabic.
Try a double tap, cancel and retry. Report issues without editing.
```

### Other assistants

Provide [SKILL.md](./SKILL.md) as instructions with the relevant project context. Share only sanitized examples. For a circular theme transition, include [reveal.html](./reveal.html). Test with reduced motion both on and off.

<p align="center"><img src="./assets/thread.png" width="460" alt=""></p>

<p align="center">
  <a href="https://github.com/GoetiaWW/goetiamode">GoetiaMode</a> &nbsp; &nbsp;
  <strong>GoetiaUI</strong> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiasec">GoetiaSec</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiaspeed">GoetiaSpeed</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-preflight">Goetia&nbsp;Preflight</a>
</p>
