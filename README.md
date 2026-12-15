# Dr.O Apps — landing page mockup

Static redesign mockup of https://droconsult.com/dr-o-apps. **Not the live site.** The form is demo-only and sends nothing.

Live preview: https://yotycodes.github.io/dro-apps-mockup/ (pro edit, EN) · Spanish: https://yotycodes.github.io/dro-apps-mockup/es.html · previous version: https://yotycodes.github.io/dro-apps-mockup/v1.html

## What changed vs. live page

| # | Issue on live page | Mockup change |
|---|---|---|
| 1 | Page cached 31 days at Cloudflare (`max-age=2678400`) with the WordPress `dro_nonce` baked into the HTML. Nonces expire in 12–24 h, so the form likely starts failing a day after each cache fill. | Can't fix in a static mockup. See **Server fix** below. |
| 2 | `noindex,nofollow` | Kept on the mockup (so it doesn't compete with the real site). Remove on live when you want search traffic. |
| 3 | No product visuals | Matching 3D renders of all 5 modules (hero panel + "Five modules" strip), a module lineup render, and a labeled **concept** of the machine-builder UI. |
| 4 | No meta description / Open Graph | Added description, OG + Twitter card, 1200×630 `img/render-og.jpg`. |
| 5 | No trust signals | "Who's behind it" section with `[placeholders]` for bio + stats. **Fill with real facts only.** |
| 6 | Tentative / internal copy ("proposed places", "Phase 0", "WordPress account") | "20 founding spots", "personal login", 4-step "what happens next". |
| 7 | Footer: unexplained INTRO/PLUS/PRO, no contact link | 3-column footer: app line, contact, login. |
| 8 | Member login duplicated in hero | Hero secondary → "See how it works"; login kept in nav only. |
| 9 | Metrics lack context; flat section contrast | Sub-captions under metrics; dark application section. |

Orange dashed `[...]` boxes = content only you can supply.

## Server fix for the form (#1)

Pick one:

**A. Exclude the page from caching (simplest).** Cloudflare → Rules → Cache Rules: `URI Path equals /dr-o-apps` (and `/dr-o-apps/`) → *Bypass cache*. Also exclude it in any WP caching plugin. Purge cache after.

**B. Keep the page cached, fetch a fresh nonce on load.**

```php
// functions.php / plugin
add_action('wp_ajax_nopriv_dro_nonce', 'dro_nonce');
add_action('wp_ajax_dro_nonce', 'dro_nonce');
function dro_nonce() {
  nocache_headers();
  wp_send_json(['nonce' => wp_create_nonce('dro_pilot_apply')]); // match the action used by wp_verify_nonce
}
```

```html
<script>
fetch('/wp-admin/admin-ajax.php?action=dro_nonce', {cache: 'no-store'})
  .then(r => r.json())
  .then(d => { document.querySelector('[name=dro_nonce]').value = d.nonce; });
</script>
```

Make sure `admin-ajax.php` isn't cached. Test: submit a real application today and again 25+ hours later.

## Images

Images:

- `img/power|sensor|controller|actuator|mechanism.jpg`: procedural Three.js renders (source: `src/parts.html`, render with `?part=<name>`).
- `img/render-lineup.jpg`, `img/render-og.jpg`: all five modules (`?part=chain`).
- `img/render-app-concept.jpg`: HTML concept of the machine builder (`src/app.html`). **Illustrative, not a screenshot.** Numbers in it are made-up examples.

- `img/stock-workshop.jpg`: [People in a Workshop](https://www.pexels.com/photo/people-in-a-workshop-9242832/) by Mikhail Nilov, [Pexels license](https://www.pexels.com/license/) (free, attribution not required). Placeholder until there's a photo of Dr.O.

Re-render: serve `src/` over HTTP, open `parts.html?part=power` etc. at 1200×900 (chain: 2400×1260) and screenshot.

## Spanish version

`es.html` is generated from `index.html` by `src/make_es.py` (exact string pairs; the script fails if any English string is missing, so the two pages can't drift). After editing `index.html`, run:

    python3 src/make_es.py .

Spanish matches the live site's register (tú, "reportes", Latin American terms). The app concept has its own Spanish render: `img/render-app-concept-es.jpg` (`src/app-es.html`).
