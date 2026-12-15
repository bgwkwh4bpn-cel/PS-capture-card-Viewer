# PS-capture-card-Viewer
A lightweight capture card viewer for iPad. Play your PS4 in Safari with a zero-lag mode, performance presets, FPS overlay, Picture in Picture, screenshots and clips.
# PS4 Viewer

A simple, lightweight web app that turns your iPad into a screen for your PS4 using a USB-C capture card. It's a single HTML file with no install and no dependencies.

## Features

- Zero-lag mode that turns off picture effects for the fastest display
- Performance presets: Instant (720p60), Balanced (1080p60), Sharp (1080p30)
- Performance overlay with FPS, frame time, worst frame and dropped frames, which you can move to any corner or drag anywhere
- Picture in Picture
- Screenshots and clip recording
- Brightness, contrast and color controls
- Crosshair marker, and an option to keep the screen on
- Liquid glass design that follows light and dark mode
- Settings are remembered between sessions

## Requirements

- An iPad with USB-C running iPadOS 17 or later
- A UVC-compatible USB capture card (USB 3.0 recommended)
- Safari

## How to use

1. Plug the capture card into the iPad and connect your PS4's HDMI to the card.
2. Open the page in Safari and allow camera access when asked.
3. Pick a preset and tap **Start playing**.
4. Tap Share, then **Add to Home Screen**, for a full-screen app.

## Notes

- A web page can't measure true input latency or network ping. The overlay shows frame timing only.
- Latency depends mostly on your capture card and its connection. Plug the card straight into the iPad if you can, and use wired headphones.
- Camera access only works when the page is hosted on its own address, such as GitHub Pages.

## License

MIT
