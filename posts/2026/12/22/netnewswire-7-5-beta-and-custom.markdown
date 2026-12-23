@title NetNewsWire 7.5 Beta and Custom UI
@pubDate 2026-12-22 22:16:12 -0800

I wrote a few months ago about my [frustrations with stock Mac UI](https://inessential.com/2026/09/22/that-about-wraps-it-up-for.html) these days, and I’ve been working since then to do something for NetNewsWire that I like better than the default Liquid Glass look.

Earlier today I released a beta of NetNewsWire 7.5 that includes that work (you can [download it](https://github.com/Ranchero-Software/NetNewsWire/releases/download/mac-7.5b4/NetNewsWire7.5b4.zip) if you want to see it). I’ll explain what I did and why.

But first, please note that this is not shipping software, and any of this may change before 7.5 actually ships.

### What I did

Most of the work went into a custom toolbar. This is the first non-NSToolbar that NetNewsWire has had in its 24 years.

The custom toolbar has a non-standard Customize Toolbar… window, with options for turning on/off Liquid Glass buttons; setting the toolbar background to translucent, solid, or gradient; showing buttons as icons, icon and text, or just text; and allowing the sidebar to go full-height or not.

It doesn’t let you rearrange the placement of toolbar buttons, but you can pick which ones to show, and you can pick a color for each one (with separate light and dark mode colors). The colors are from a popup menu (mostly system colors) rather than a color picker.

Another area that got attention was the sidebar, with a new setting for the background: it can be system (translucent) or a solid color (gray, a nice blue, slate, or ink).

The last area that got significant attention was the default article theme. It was originally designed almost 10 years ago, and it was time for a refresh. (The old default theme has been renamed to Evergreen, and it’s included in the app for anyone who prefers it.)

### Why I did this

The point of all this is to cut back on all the extra translucency since macOS 26. It’s distracting and busy and it takes away from the calm people want from their RSS reader.

(I use the word *calm* on purpose — in the past year or so it seems like this word comes up over and over. A [search on *calm RSS reader*](https://duckduckgo.com/?ia=web&origin=funnel_home_website&t=h_&q=calm+RSS+reader) shows what I mean. One of the most popular themes in the NetNewsWire Themes gallery [is called Calm](https://dave-atx.github.io/nnw-theme-marketplace/themes/calm/). Etc.)

### Screenshots

(Click on the small version to see the big version.)

First, as a reminder: here’s what the current shipping version 7.4.1 of NetNewsWire looks like.

<a href="https://inessential.com/images/nnw-7.4.1.png"><img src="https://inessential.com/images/nnw-7.4.1.png" width=300></a>

And here’s what the new beta looks like by default — it’s meant to look like an evolution of the current shipping look.

The sidebar uses Nice Blue, which is opaque, but the toolbar is translucent (though more frosted than NSToolbar is), and it uses Liquid Glass buttons in the toolbar.

<a href="https://inessential.com/images/nnw-7.5-default.png"><img src="https://inessential.com/images/nnw-7.5-default.png" width=300></a>

You can customize it from there, of course. Instead of a full-height sidebar, you can have the toolbar go all the way across. And turn off the Liquid Glass buttons. (I like this as a sunny, snowy look.)

<a href="https://inessential.com/images/nnw-7.5-full-width-toolbar.png"><img src="https://inessential.com/images/nnw-7.5-full-width-toolbar.png" width=300></a>

The point of all this isn’t to turn back the clock to some imagined golden age — my hope is that the excessive translucency is a phase and that what I’ve done here is more modern, not less.

But, just for fun, because I felt like it, I *did* create a throwback option, an old school gradient toolbar.

<a href="https://inessential.com/images/nnw-7.5-gradient-toolbar.png"><img src="https://inessential.com/images/nnw-7.5-gradient-toolbar.png" width=300></a>

The sidebar got some new background color options besides blue. I like the high contrast of Ink.

<a href="https://inessential.com/images/nnw-7.5-ink-sidebar.png"><img src="https://inessential.com/images/nnw-7.5-ink-sidebar.png" width=300></a>

Here’s a version using slate for the sidebar. The toolbar icons are all set to gray here. It’s also using some features already in the current shipping version — the Column Layout and turning off feed icons in the sidebar and in the timeline.

For great calm. 🎩

<a href="https://inessential.com/images/nnw-7.5-slate.column-layout.png"><img src="https://inessential.com/images/nnw-7.5-slate.column-layout.png" width=300></a>

I didn’t forget dark mode, of course — all of this is available there, too. In this screenshot I’ve turned on grayscale feed icons (available in the shipping version) and also switched to gray for timeline unread indicators (new in the beta).

<a href="https://inessential.com/images/nnw-7.5-dark.png"><img src="https://inessential.com/images/nnw-7.5-dark.png" width=300></a>

I know, I definitely know, that some people are going to prefer the current shipping version, the version with the strictly-adhered-to Liquid Glass UI. I will not be surprised when I hear that take, perhaps even often. But my bet is that more people than not will prefer this new thing.
