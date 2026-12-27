# sunwallbysidbasically
A Claude skill that turns serious, data-heavy ideas into one witty, story-led illustration. Painterly ink, sunlit walls, one idea per picture.


![A gardener on a ladder clips a tall hedge into a sleepy bear beside a shorter, plain hedge](sample-illustrations/27-12-2026-topiary-story-graph.png)

## What it does

Give it a script, report, stat or slide. Sunwall finds the most surprising point, turns it into a one-sentence story and directs a single picture around it. The facts stay serious. The picture makes them easy to enjoy.

It is made for founders, designers, agencies and anyone who presents heavy information.

- **One idea per picture**, clear in about two seconds
- **Data as story:** the objects in the scene are the chart
- **Colour from the topic**, with the same ink, plaster and sunlight every time
- **Honest graphs:** shared baselines, measured ratios and named sources

## Before you start

- **A Claude account.** Skills work on every plan.
- **An image tool connected to Claude,** such as Figma, Higgsfield or Invideo. These usually charge their own credits. Without one, the skill gives you the story and a finished prompt to use elsewhere.

## Install

### Claude on web or desktop

1. Download [`sunwall-illustrations.zip`](sunwall-illustrations.zip). Don't unzip it.
2. In Claude, open **Settings > Capabilities** and check that **Create and edit files** is on.
3. Open **Plugins** in the sidebar, or go to [claude.ai/plugins](https://claude.ai/plugins).
4. Click **Add**, choose **Upload plugin** and select the ZIP. It will appear under **Your plugins**.

If your sidebar still says **Customize**, go to **Customize > Skills**, click **+**, then **Create skill** and **Upload a skill**.

On a Team or Enterprise plan, an owner may need to allow skills first. See Claude's [guide to using skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code

```bash
git clone https://github.com/sidbasically/sunwallbysidbasically.git
mkdir -p ~/.claude/skills
cp -r sunwallbysidbasically/sunwall-illustrations ~/.claude/skills/
```

To share it with a team, copy the folder into `.claude/skills/` inside your project instead. If it doesn't show up, run `/reload-skills`.

### Update

Download the new ZIP and upload it again, or run `git pull` and repeat the copy step.

## Use

Mention Sunwall in your request, or type `/sunwall-illustrations`.

**One idea**

> Make a Sunwall illustration for this idea: most of our features never get used. It's for a deck, 16:9.

**A graph**

> Turn this data into a Sunwall graph for a reel, 9:16: [paste numbers and source]

**A full script**

> Use Sunwall to illustrate this script. Give me a shot list first: [paste script]

You get the artwork without text, plus a headline, labels and a source line to add in your own layout.

## Samples

Both samples tell the same story: AI companies spent more on US advertising in the first eight months of 2026 than in 2023 to 2025 combined. The heights are illustrative.

| Story graph | Simple graph |
|---|---|
| ![Gardener shaping a tall hedge into a bear](sample-illustrations/27-12-2026-topiary-story-graph.png) | ![Two coin stacks with a plush toy on the taller one](sample-illustrations/27-12-2026-coin-stacks-graph.png) |
| Trust is being groomed on purpose | The money is buying cuteness |

Figures are from MediaRadar, as reported in the press.

## What's inside

```
sunwall-illustrations/        The skill: SKILL.md and style references
sunwall-illustrations.zip     The same skill, ready to upload to Claude
sample-illustrations/         Finished examples
```

## Licence

See [LICENSE](LICENSE). Made by [@sidbasically](https://www.instagram.com/sidbasically/).
