---
title:  "Heatmap-like calender with color gradient and emojis in Obsidian" 
excerpt: "Set up your heatmap-like calender using a custom weekly color gradient and emojis in your Obsidian vault."
post_date: 2026-12-17
date: 2026-12-17
header:
  teaser: /assets/images/posts/2026-12-17-obsidian-phd-vault-heatmap-calender-wet-lab-thumbnail.png
categories:
  - obsidian
tags:
  - obsidian
  - tutorial
  - tip
---

![Screenshot of Wet Lab heatmap calender with color gradient and emojis.](/assets/images/posts/2026-12-17-obsidian-heatmap-calender1-wet-lab-crop.png)

I wanted a fun way to visualize time distributed across wet lab and dry lab as a scientist who was generating data and analyzing it. I decided to use a color gradient that repeats every week. Additionally, it was important to distinguish which days worked were on the weekend and keep those a very different color for clear visualization.

Here is how to use the advanced settings in `heatmap-tracker` with `dataviewjs` to add a color gradient for the weekdays, red color for weekends, and emoji's for various unique days.

{: .notice--danger}
**IMPORTANT**: The code was initially written for `HeatmapCalender` [plugin](https://github.com/Richardsl/heatmap-calendar-obsidian) before the switch to `Heatmap Tracker` [plugin](https://github.com/mokkiebear/heatmap-tracker). It is still compatible as of December 2026. Review the `Heatmap Tracker` plugin documentation for more information. 

# The colors

First, pick the colors. You can find color gradient examples or [create your own](https://coolors.co/gradient-palette/f3f520-59d102?number=5) on the [coolors](https://coolors.co) website (not sponsored). 

![Screenshot of Gradient Palette from coolors.](/assets/images/Coolors_gradient_palette_screenshot.png)

The color scheme does not necessarily have to be a gradient. The important thing is that the colors are listed in the order you want for each day of the week. In the following example, Monday through Friday is an orange to green gradient and Saturday and Sunday are both the same color red. We will use the `intensity` feature to tell the plugin that there are exactly seven color "intensities" (starting from the first color at intensity `0`).

```js
colorScheme: {
    customColors: ["#FF8800","#CFA22C","#9EBB58","#6ED584","#3DEEB0","#FF0000","#FF0000"]},
    intensityScaleStart: 0,
    intensityScaleEnd: 6, 
```

{: .notice--primary}
**NOTE**: In my Obsidian vault, my calender is set to start the week on Monday, so the red weekend colors are listed at the end of the color gradient.

Now that we know what colors we want for each day of the week, we need to determine the day of the week for each daily note to assign the correct color. The code will get the date from the filename and then the day of the week from this date. The result is an integer from 0-6.

```js
const dateStr = page.file.name;
const date = new Date(dateStr);
let dayOfWeek = date.getDay();
```

So if the date falls on a Monday (and the calender is set to start the week on Monday), the integer will be 0. Based on the color intensity setting and provided color gradient from the earlier code block, the `heatmap-tracker` will use the orange color (#FF8800) on that particular date if the conditions are met.

---

# The emojis

I also like to keep track of unique days such as sick days, days off, and conference days. 

First, find the content. Since YAML frontmatter entries have different property types, the content must be clearly defined. For example, if you are recording a conference attendance into your daily notes, you might prefer to write the name of the conference in the YAML rather than have it be a true or false check box.

```yml
### example of each property type in YAML
---
conference: ASHG 2025 Annual Meeting
conference: true
---
```

Therefore, the code should handled both types for a particular content. 

```js
const hasSick = page.sick_day === true;
const hasDayOff = page.day_off === true;
const hasHoliday = page.holiday === true || typeof page.holiday === 'string';
const hasConf = page.conference === true || typeof page.conference === 'string';
```

After specifying the content you want to track, assign the appropriate emoji.

```js
if (hasHoliday) {content = "❎";
} else if (hasDayOff) {content = "❌";
} else if (hasSick) {content = "🤢";
} else if (hasConf) {content = "🛩️";
}
```

{: .notice--primary}
**NOTE**: Only the first matching content will determine the emoji used. For example, if you were sick on a holiday, the holiday emoji will be used (with this code block). Therefore, set the order reflecting priority. 

Since adding content (like an emoji) is separate from the color, both can be added to a day on the calender. Therefore, you can also visualize days like a scenario where it's a day off but you still did some wet lab that day. 

The code will apply the color gradient if the conditions are met, otherwise use the default color background (regardless of the content).

```js
{
  entry.customColor = undefined;
} else {
  entry.customColor = "#333333";
}
```

---

# The visualization

Now you can use this style of visualization on anything you want to track!

Since our lab was also doing sequencing in-house on various Nanopore sequencers, I also included days the sequencer was in use along with the wet and dry lab days.

With a daily note YAML frontmatter that looks something like this:

```yml
wet_lab: true
dry_lab: true
sequencing:
  - project_name
```

You can get a visualization that looks something like this:

![Screenshot of Wet Lab, Dry Lab, and Sequencing heatmap calender with color gradient and emojis.](/assets/images/posts/2026-12-17-obsidian-heatmap-calender1-wet-dry-sequencing-crop.png)

---

# The code

Get the full code from the example [Obsidian PhD vault GitHub repo](https://github.com/jazsakr/phd_vault).

Make sure to replace the variables at the top of the `dataviewjs` code block with your own query, folder path, colors, etc. You can also change the emojis or the content in the middle of the code block.

```yaml
// update the following 
const whatToTrack = "wet_lab"; // yaml entry/query
const heatmapTitle = "Wet Lab 🥼";
const heatmapSubtitle = "Wet lab for all experiments";
const dailyNotesFolder = "Vault/Daily Note";
const heatmapColors = ["#FF8800","#CFA22C","#9EBB58","#6ED584","#3DEEB0","#FF0000","#FF0000"];
```

You can find examples of the full code with (click the link):

[colors and emojis](https://github.com/jazsakr/phd_vault/blob/main/Lab/Lab%20logs/Productivity%20log%20(colors%20and%20emojis).md){: .btn .btn--primary} [colors only](https://github.com/jazsakr/phd_vault/blob/main/Lab/Lab%20logs/Productivity%20log%20(colors%20only).md){: .btn .btn--primary} [emojis only](https://github.com/jazsakr/phd_vault/blob/main/Lab/Lab%20logs/Productivity%20log%20(emojis%20only).md){: .btn .btn--primary}