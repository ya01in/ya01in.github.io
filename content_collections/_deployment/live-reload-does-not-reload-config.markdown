---
layout: post
title: "Live Reload Does Not Reload Config"
---

## Problem

After adding another category of my content, the files I put in the subfolder
did not get rendered.

## Cause

`bundle exec jekyll serve --livereload` does not reload the config file.

## Solution

1. Restart the web server after modifying the config file.
