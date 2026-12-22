# Restyling a builtinbio page

Only the look changes; projects, links and text stay the same. Send just the fields
that change to `set_theme`, or a preset name to start from.

A builtinbio portfolio theme is JSON. Send only the fields you want to change.
- mode: "dark" | "light"
- colors: { bg, surface, ink (text), muted (secondary text), accent, accent2, line (borders) } — hex only, e.g. "#1a2b3c" or "#ffffff20" with alpha
- fonts: { display (headings), body, mono } — one of: Space Grotesk, Inter, Manrope, Sora, Outfit, Syne, Unbounded, Bricolage Grotesque, Archivo Black, Work Sans, Rubik, Nunito, IBM Plex Sans, Fraunces, Playfair Display, Instrument Serif, DM Serif Display, Lora, EB Garamond, JetBrains Mono, IBM Plex Mono, Space Mono, VT323, Press Start 2P, Caveat
- radius: 0–32 (corner roundness in px)
- layout: { hero: left|center|split|banner, grid: cards|list|bento|gallery, width: narrow|normal|wide }
- card: glass|flat|outline|brutal|soft
- background: aurora|glow|grid|dots|gradient|plain
- sections: ordered list from hero, links, featured, work, newsletter (hero is always first, work is always included; omit a section to hide it)
- labels: { work, featured, hello } — section headings and the greeting above the name (≤40 chars; omit hello for "Hey, I'm 👋", "" to hide it)
- effects: { animate: boolean (entrance + scroll reveals), uppercaseLabels: boolean, tilt: boolean (3D card tilt + glare), sparkle: boolean (shimmering name, confetti avatar, pulsing live dots) }
- customCss: optional extra CSS (≤8000 chars) for anything the fields can't express. It is scoped to the portfolio (the "Claim your Builtinbio page" badge is outside it and can't be changed). Useful hooks: .pf-hero, .pf-name, .pf-headline, .pf-bio, .pf-avatar, .pf-links, .pf-btn, .pf-section-title, .pf-grid, .pf-card, .pf-card-media, .pf-card-title, .pf-card-desc, .pf-badge, .pf-newsletter. CSS variables: --pf-bg --pf-surface --pf-ink --pf-muted --pf-accent --pf-accent-2 --pf-line --pf-radius --pf-font-display --pf-font-body --pf-font-mono. No @import; url() only for https images.
Keep text readable: ink must contrast strongly with bg and surface.
