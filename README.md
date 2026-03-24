# Multiple Windows Pointer Sync

A small browser demo that keeps a floating ID card synced to the pointer position across multiple windows using `BroadcastChannel` and screen-based coordinate mapping.

## Preview

| Demo | GIF |
| --- | --- |
| Shared pointer position across multiple browser windows. | ![Demo](demo.gif) |


## What it does

- Tracks pointer movement in the active window
- Broadcasts pointer coordinates to other open windows with the same page
- Repositions and tilts the card based on the shared pointer location
- Uses screen coordinates so movement stays aligned across separate windows

## Files

- [card.html](card.html) — standalone demo page

## How to use

1. Open [card.html](card.html) in your browser.
2. Open the same file in a second browser window.
3. Move the mouse in either window.
4. Watch the card mirror the shared pointer position across both windows.

## Notes

- Best suited for modern browsers with `BroadcastChannel` support.
- Due to browser focus limitations, if you want to demonstrate both windows appearing active at the same time, open the second window with DevTools/inspection enabled.
- Because this is a single-file demo, no build step or dependencies are required.
