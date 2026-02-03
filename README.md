# Better YouTube Embedder

A privacy and performance optimized YouTube video embed code generator.

## Why?

Standard YouTube embeds come with drawbacks:
- **Privacy concerns**: YouTube sets tracking cookies on your visitors
- **Performance impact**: Embeds load heavy iframes immediately, slowing down your page
- **Poor Core Web Vitals**: Iframe loading hurts LCP and other performance metrics

## How it works

This tool generates embed code that:

1. **Shows a thumbnail** - Displays the video's cover image directly from YouTube
2. **Lazy loads the player** - The iframe only loads when the visitor clicks to play
3. **Uses youtube-nocookie.com** - The cookie-free domain prevents tracking until playback
4. **Self-contained code** - All styles and scripts are inline, no external dependencies

## Features

- 🔒 **Privacy-first** - Uses `youtube-nocookie.com` domain
- ⚡ **Performance optimized** - No iframe loaded until user interaction
- 📋 **Copy-paste ready** - Generated code is fully self-contained
- 🎨 **Native play button** - SVG-based YouTube play icon overlay
- 📱 **Responsive** - Maintains the selected aspect ratio at any width
- 🎬 **YouTube Shorts support** - Paste Shorts URLs like `https://www.youtube.com/shorts/<id>`
- ↕️ **Vertical mode** - Optional 9:16 aspect ratio (auto-enabled for Shorts)
- 🎨 **Customizable** - Optional settings for cover image and play button style (color and shape)

## Use cases

Perfect for:
- Blog posts
- News articles
- Documentation sites
- Any content where you want to embed YouTube videos without compromising visitor privacy or page performance

## Usage

1. Open the tool
2. Paste a YouTube video URL
3. Click "Generate Embed Code"
4. Copy the generated HTML code
5. Paste it into your website

## License

MIT
