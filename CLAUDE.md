# Open Design CC

This is a Claude Code design workspace. Use the `/design` skill to generate HTML designs.

## How to Use

Invoke the skill:
```
/design
```

Claude will:
1. Ask what you want to build (or describe it directly)
2. Show available design systems — pick one to set the visual style
3. Show available templates — pick one that matches your use case
4. Generate `output/<name>/index.html` — open it in a browser to preview

## Available Resources

### Design Systems (`design-systems/`)
25 curated systems covering starters, AI tools, SaaS, finance, consumer brands, and specialty styles.
Each system provides `DESIGN.md` (style guide prose) and `tokens.css` (CSS custom properties).

### Templates (`design-templates/`)
8 common templates:
- `saas-landing` — SaaS marketing landing page
- `dashboard` — Data dashboard with charts/stats
- `web-prototype` — General web prototype
- `mobile-app` — Mobile UI mockup (HTML)
- `blog-post` — Article/blog layout
- `simple-deck` — HTML presentation slides
- `docs-page` — Documentation page
- `email-marketing` — HTML email template

### Output (`output/`)
All generated designs land here. Each design gets its own folder: `output/<name>/index.html`.

## Tips

- Describe your product or use case and Claude will recommend a fitting design system + template.
- After generation, open the HTML file directly in Chrome/Firefox — no server needed.
- Re-run `/design` any time to generate a new design with different choices.
