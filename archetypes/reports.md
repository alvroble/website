+++
title = '{{ replace .File.ContentBaseName "-" " " | title }}'
date = '{{ .Date }}'
draft = true
description = "One or two sentences that say what you built and the main result. Search engines and link previews show this."
categories = ["AI Reports"]
tags = []
# Optional: a photo or screenshot in this folder to use as the social preview.
# image = "images/cover.png"

# What the AI did. Shown in a box at the top of the report.
[ai]
  models = ["Claude Opus 5.5"]
  tools = ["Claude Code"]
  role = "Wrote most of the code from my prompts; I reviewed, tested and fixed it."
  human = "Design, review, testing and this write-up."

# Optional numbers shown as tiles under the title.
[[metrics]]
  label = "Time spent"
  value = "6 h"
[[metrics]]
  label = "Lines changed"
  value = "1,240"
[[metrics]]
  label = "Prompts"
  value = "38"
+++

## What I wanted to build

## How I worked with the AI

## Results

{{ "{{" }}< bars title="Where the time went (hours)" unit="h" >}}
Planning | 1
Prompting and reviewing | 3
Manual fixes | 1.5
Writing this report | 0.5
{{ "{{" }}< /bars >}}

## What worked and what didn't

## Would I do it again?
