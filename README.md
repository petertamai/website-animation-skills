# Website animation skills for AI

AI can build your whole website. But the moment something moves, everybody can see that AI made it.

These free skills fix that. They work with Claude Code, and most of them also with Cursor, Codex and other AI coding tools.

## The three to start with

| Skill | Use it for | Made by |
|---|---|---|
| [GSAP skills](https://github.com/greensock/gsap-skills) | Animates anything on the page: single moves, long sequences, and scroll | GreenSock (official) |
| [Three.js skills](https://github.com/CloudAI-X/threejs-skills) | Real 3D in the browser (WebGL and WebGPU) | CloudAI-X (community) |
| [Motion AI Kit](https://github.com/motiondivision/ai-kit) | Buttons, menus, pop-ups, springs | Motion (official) |

## Install

Run these in your project folder:

```bash
npx skills add https://github.com/greensock/gsap-skills
npx skills add cloudai-x/threejs-skills
npx motion-ai
```

All three are free. Motion also has a paid plan, Motion+, for performance audits and more example code. You don't need it to start.

## Which one do I need?

- **Text, pictures or whole sections that move, in a sequence or on scroll:** GSAP
- **A 3D object or scene:** Three.js
- **A button, menu or pop-up:** Motion

You don't need all of them on every website. Three.js is heavy, so use it only when you really want 3D.

## What to tell your AI

Copy one of these and change the words in brackets.

**Scroll**
> Use the GSAP skills. When I scroll to [the features section], show the cards one after another. Keep it short and smooth.

**Buttons and menus**
> Use the Motion skill. Make [the mobile menu] open and close smoothly. It must still feel right when I click fast.

**3D**
> Use the Three.js skills. Put [a slowly turning product] at the top of the page. It must run smoothly on a phone.

**The final check** (needs Emil Kowalski's skills, see "More tools")
> Use the review-animations skill. Check every animation on this page, tell me what is wrong, and tell me which ones to remove.

## Five rules for animations that don't look like AI

1. **Every animation needs a reason.** If it doesn't help the visitor, remove it.
2. **Start fast, end slowly** when something comes in. This is called ease-out.
3. **Keep it short.** Around 150 to 300 milliseconds is a good start for buttons and menus.
4. **Move only position, size, rotation and opacity.** Animating width or height can make the page slow. [Why](https://web.dev/articles/animations-guide)
5. **Respect people who switched motion off.** Ask your AI to support [prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion).

## More tools

- [React Three Fiber](https://github.com/pmndrs/react-three-fiber): Three.js for React
- [Emil Kowalski's skills](https://github.com/emilkowalski/skills): teach your AI good taste, the right curve, the right speed, and what should not move. Install: `npx skills@latest add emilkowalski/skills`
- [Lenis](https://github.com/darkroomengineering/lenis): smooth scrolling
- [Anime.js](https://github.com/juliangarnier/anime): another free animation library

These projects belong to their authors. This is only a list with links. The install commands are copied from the authors' pages; I have not run every one myself. Checked on 26 December 2026.
