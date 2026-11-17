# 05: Recovering a lost prototype from browser memory

## Symptom

The goal was to keep every version of the map explorer to show how the project evolved. The original July prototype had been overwritten by a newer build at the same file path. A browser tab still showed the original, so it was saved with "Save Page As." The saved file turned out to be the new build.

## Hypotheses

1. The wrong tab was saved.
2. The browser re-reads the file from disk when saving, instead of saving what is on screen.

## Tests

Compared the saved file's header date with the tab's visible header date. They did not match: the save had captured the new file.

## Root cause

For local files, the browser re-fetches the source on save. The page in memory was the only remaining copy of the original.

## Fix

Used the browser's developer tools to copy the live page's full document from memory, then ran a cleanup script to remove the changes the mapping library makes to the page at runtime. The recovered file's date confirmed it was the genuine original. The build now writes a timestamped copy on every run, and the project is under git.

## Lesson

Version outputs automatically from the first build. When a file is lost, ask where else the content still exists (here, a running tab) before reaching for backups.
