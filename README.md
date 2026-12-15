# Dr.O Apps — landing page mockup

Static redesign mockup of https://droconsult.com/dr-o-apps. **Not the live site.** The form is demo-only and sends nothing.

Live preview: https://yotycodes.github.io/dro-apps-mockup/

## What changed vs. live page

| # | Issue on live page | Mockup change |
|---|---|---|
| 1 | Page cached 31 days at Cloudflare (`max-age=2678400`) with the WordPress `dro_nonce` baked into the HTML. Nonces expire in 12–24 h, so the form likely starts failing a day after each cache fill. | Can't fix in a static mockup. See **Server fix** below. |
| 2 | `noindex,nofollow` | Kept on the mockup (so it doesn't compete with the real site). Remove on live when you want search traffic. |
| 3 | No product visuals | Real-part photos for all 5 modules (hero panel + "Five modules" strip) + a marked slot for a real app screenshot/GIF. |
| 4 | No meta description / Open Graph | Added description, OG + Twitter card, 1200×630 `img/og.jpg`. |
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

## Image credits

All from Wikimedia Commons, cropped/resized:

- `img/power.jpg`: [Bench power supply](https://commons.wikimedia.org/wiki/File:Bench_power_supply.jpg) — Derrick Parker, CC0
- `img/sensor.jpg`: [HC SR04 Ultrasonic Module](https://commons.wikimedia.org/wiki/File:HC_SR04_Ultrasonic_Module.jpg) — Suyash Dwivedi, CC BY-SA 4.0
- `img/controller.jpg`: [Arduino & breadboard, mounted](https://commons.wikimedia.org/wiki/File:Arduino_%26_breadboard,_mounted.jpg) — TreyDanger, CC BY 2.0
- `img/actuator.jpg`: [28BYJ-48 stepper with ULN2003](https://commons.wikimedia.org/wiki/File:28BYJ-48_unipolar_stepper_motor_with_ULN2003_driver.jpg) — Kushagra Keshari, CC BY-SA 4.0
- `img/mechanism.jpg`: [Engrenages 2](https://commons.wikimedia.org/wiki/File:Engrenages_2.jpg) — Bachelot Pierre J-P, CC BY-SA 3.0
- `img/lab.jpg`, `img/og.jpg`: [E-Week Mechatronics Lab Tour](https://commons.wikimedia.org/wiki/File:E-Week_Mechatronics_Lab_Tour_(12645056553).jpg) — UC Davis College of Engineering, CC BY 2.0

CC BY / BY-SA require the attribution to stay on the page (it's in the footer). The lab photo shows identifiable students; swap it for your own photo before production use.
