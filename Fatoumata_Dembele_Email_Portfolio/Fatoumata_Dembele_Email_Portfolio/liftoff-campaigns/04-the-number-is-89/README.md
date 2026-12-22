# The number is 89%

**Client:** Lisa Blunt Rochester for Senate  
**Built at:** Liftoff Campaigns  
**Sent:** March 16, 2026  
**Role:** Hand-coded from scratch in HTML/CSS (no drag-and-drop builder)

[View the code](index.html) · [See how it looks](preview.jpg) · [Back to all emails](../../README.md)

## Overview
A data-driven fundraising email that turns a single statistic into a visual: a live-text bar chart built from block characters, no image required.

## What I built
- HTML-only “bar chart” (█ and ░ characters in a colored span), so the stat renders even with images off
- Custom preheader text set in a hidden span with mso-hide:all
- Two bulletproof DONATE buttons with a heavy bottom border for a pressable look
- Signature photo and a reusable blue footer module with SMS opt-in and paid-for disclaimer

## How it looks
![The number is 89% email preview](preview.jpg)

## Code highlight
```html
<p align="left" style="font-family: Verdana, Geneva, sans-serif; color: #000000; font-size: 18px; line-height: 135%;">Team, when it matters most, Senate Republicans fall in line.</p>

<p align="center" style="font-family: Verdana, Geneva, sans-serif; color: #000000; font-size: 18px; line-height: 135%;"><strong>🟨 Senate REPUBLICANS voted with Trump's agenda 🟨<br>
<span style="color: #980000;">████████████████████</span>░░ 89%</strong></p>

<p align="left" style="font-family: Verdana, Geneva, sans-serif; color: #000000; font-size: 18px; line-height: 135%;"><em>Eighty-nine percent.</em></p>
```

> Note: All links are set to `#`. This copy comes from the public Archive of Political Emails, which removes live links; recipient tracking has been removed.
