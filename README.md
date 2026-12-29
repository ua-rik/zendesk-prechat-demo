# Zendesk pre-chat form: demo site

Plain static pages. Each product page loads one script, `prechat.js`, with its product group:

```html
<a href="#" data-prechat-open>Contact support</a>
<script src="prechat.js" data-group="coreldraw" defer></script>
```

**Contact support** opens the pre-chat form in a popup (name, e-mail, product, OS, version,
issue type, problem). **Start chat** sets the ticket fields (`conversationFields`) and the
conversation metadata (`conversationMetadata`) and opens the native Zendesk Web Widget, with the
form summary sent as the visitor's first message.

* `index.html`: links to all product pages.
* `<product_group>.html`: one page per product group; only the `data-group` value differs.
  `data-group` takes the product_group code (`cdgs`, `wz`, `psp`, ...), and the same code is
  sent to Zendesk as `metadata.product_group`.
* `prechat.js`: all logic and the product data; generated, do not edit by hand.
* `prechat.css`: the form's look (optional). The script adds only bare popup layout at zero
  specificity, so a site can use this file, change it, or style the `.zp-*` classes itself.
* `site.css`: the demo pages and the debug panel only.
* The panel on the right of each product page shows what happens: `product_group`, the form values
  as they are typed, the ticket fields and metadata sent to Zendesk, the first message, and every
  action (zE calls, callbacks, widget events). It is demo-only and lives in the page HTML.
* After the widget opens, the script waits for the AI agent's greeting, then sends the form
  summary into that conversation (`sendMessage`). If the visitor writes first, nothing is sent.

Script attributes: `data-group` (omit: the visitor picks the group), `data-widget-key`
(default: production Corel widget), `data-account` (`production` or `sandbox` field ids).
Add `?prechat=dry` to a page URL to run without Zendesk (calls go to the browser console).

The widget is the **production** Corel widget: a submitted form starts a real chat and ticket.
The site's domain must be allowed in the widget's security settings in Zendesk Admin Center.

product_group codes: `wz` (WinZip), `wzu` (WinZip Utilities), `cdgs` (CorelDRAW), `psp` (PaintShop Pro), `painter` (Corel Painter), `vs` (VideoStudio), `asp` (AfterShot Pro), `wp` (WordPerfect), `pm` (PhotoMirage), `gravit` (Gravit Designer), `roxio` (Roxio), `pinnacle` (Pinnacle), `windvd` (WinDVD), `simplestar` (SimpleStar), `reviversoft` (ReviverSoft), `corel` (Corel (other)).
