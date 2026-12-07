---
layout: post
title: "WDM is Error"
---

## Problem

The wdm cause the `bundle install` to fail

## Cause

wdm (0.1.1) is an unmaintained Windows file-watcher gem (often pulled in by Jekyll)
that calls rb_thread_call_without_gvl without including the proper header in
modern C/Ruby 3.4 (x64-mingw-ucrt), and modern compilers treat implicit function
declarations as errors (-Wimplicit-function-declaration).

## Solution

1. Open your Gemfile and remove or comment out the wdm line
   (often gated by :mingw, :x64_mingw, or :mswin).

2. Re-run Bundler:

    ```PowerShell
    bundle lock --remove-platform x64-mingw-ucrt
    bundle install
    ```

## Reference

1. [stack overflow: Does minima dark skin work on github pages?](https://stackoverflow.com/questions/68518590/does-minima-dark-skin-work-on-github-pages)
