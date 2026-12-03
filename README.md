# Immersive Websites

**`sites-imersivos`** is an agent skill for designing and building distinctive, interactive websites. It pairs the clarity and precision of premium product launches with art direction grounded in each client's brand, industry, and audience.

Use it for a new brand site, an editorial redesign, a portfolio, or a launch page with richer product storytelling. The skill helps the agent choose between photography, motion, video, and 3D based on what the visitor needs to see and do.

## Install

Download [sites-imersivos.zip](https://github.com/eksites/sites-imersivos/releases/latest/download/sites-imersivos.zip). Keep the `sites-imersivos` folder and its `references` together.

| Platform | Where to install | How to invoke |
| --- | --- | --- |
| Codex | Extract to `~/.agents/skills/sites-imersivos/` for personal use or `.agents/skills/sites-imersivos/` inside a project. | `$sites-imersivos` |
| Claude Code | Extract to `~/.claude/skills/sites-imersivos/` for personal use or `.claude/skills/sites-imersivos/` inside a project. | `/sites-imersivos` |
| Claude web or Cowork | In **Customize → Skills**, choose **Upload a skill** and upload the ZIP unchanged. | Ask Claude to use the **sites-imersivos** skill. |
| Google Antigravity | Extract to `~/.gemini/config/skills/sites-imersivos/` for every workspace or `.agents/skills/sites-imersivos/` inside one workspace. | `/sites-imersivos` |

`~` means your user directory. On Windows, it is normally `C:\Users\<your-name>`. If a new skill is missing from the command list, try a new session.

[Codex documentation](https://learn.chatgpt.com/docs/build-skills) · [Claude Code documentation](https://code.claude.com/docs/en/skills) · [Claude ZIP import](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Antigravity documentation](https://antigravity.google/docs/skills)

## Use it

Open the target project and provide the brand assets, the intended audience, and the main action visitors should take. For a redesign, tell the agent which flows and integrations to preserve. Include any media you already have and the content the site can safely claim.

**New site**

> Use $sites-imersivos to build a portfolio for an architecture studio. Use the supplied project photography to tell the story, make the gallery easy to browse on a phone, and lead visitors to a consultation request.

**Existing site**

> Use $sites-imersivos to redesign this restaurant site. Keep the current menu, prices, cart, and checkout. Give the hero a distinct art direction, keep all menu items browsable together, and optimize the supplied 3D model for mobile.

In Claude Code or Antigravity, start the prompt with `/sites-imersivos` in place of the Codex mention.

## What the skill covers

- **Art direction by industry.** A visual concept tied to the brand, expressed through type, color, composition, lighting, and motion.
- **Interactions with a purpose.** Scroll scenes, product exploration, comparisons, and state-driven feedback where they improve discovery or usability.
- **Mobile and accessibility.** A composition that works on narrow screens, distinct touch and pointer behavior, keyboard support, reduced motion, and static fallbacks.
- **Media performance.** Guidelines for model compression, texture cleanup, responsive images, and rendering on demand.
- **Redesigns with working integrations.** Verification of existing workflows, data, routes, and the deployed result when publication is requested.

## Files

- [Skill instructions](sites-imersivos/SKILL.md)
- [Art direction and examples by industry](sites-imersivos/references/art-direction.md)
- [Media, 3D, and performance](sites-imersivos/references/media-and-3d.md)
