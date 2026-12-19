=== SFLWA System Email Wrapper ===
Contributors: sflwa
Tags: email, wrapper, wp_mail, notifications, templates
Requires at least: 7.1
Tested up to: 7.2
Requires PHP: 8.3
Stable tag: 1.1.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Wraps outgoing WordPress email bodies in a clean HTML frame while leaving mail headers, sender addresses, and SMTP routing untouched.

== Description ==

SFLWA System Email Wrapper is built around a single, straightforward idea: act as a clean "picture frame" around WordPress email bodies without turning email styling into a complex layout builder.

Many email styling plugins pack in full visual builders, customizers, template overrides, and extra utilities that can feel overwhelming—even for technical users—or create unexpected conflicts when you already rely on a dedicated SMTP/mailer plugin for delivery and logging. This plugin intentionally keeps its options focused and practical:

* **Body-only wrapping:** Wraps outgoing email bodies in a clean HTML frame and ensures an HTML content type without overriding `From` headers or interfering with SMTP routing plugins.
* **Header flexibility:** Supports showing a logo image, header text, or both together at the top of wrapped messages, with `#000000` default body text for clear readability.
* **Dynamic site tokens:** Evaluates `{year}`, `{site_name}`, and `{site_url}` dynamically when each email is rendered so updates to your site title or URL take effect automatically without stale hardcoded values.
* **Mail-capable plugin opt-outs:** Detects installed plugins that send or filter mail (excluding SMTP mailers and the wrapper plugin itself) so you can opt specific plugins out of wrapping on a dedicated tab.
* **Live frame preview:** Includes a live preview tab in **Settings -> Email Wrapper** so you can inspect the frame without sending test emails or duplicating SMTP logs.

A sincere thank you to **WebCami** for supporting this work on GitHub.

== External services ==

This plugin includes a shared SFLWA Support handler (`sflwa-support-handler.php`) that connects to external services only when triggered in the WordPress admin area:

* **Optional Plugin Registration (South Florida Web Advisors):** When an administrator explicitly clicks a registration button on the SFLWA Support dashboard or plugin support page, the site sends a `POST` request to `https://southfloridawebadvisors.com/wp-json/sflwa/v1/submit-plugin-info` containing the `plugin_name` and `website_url` to record optional usage registration. Nothing is sent automatically on install, activation, or page load.
  * Service provided by: South Florida Web Advisors, Inc.
  * Privacy Policy: https://southfloridawebadvisors.com/privacy-policy/
  * Terms of Service: https://southfloridawebadvisors.com/terms-of-service/

* **WordPress.org Plugin Directory Check:** When viewing the SFLWA Support dashboard or plugin support page, the plugin may check whether the plugin slug exists on WordPress.org (via `plugins_api()`) and cache the result for 12 hours so it can display a link to the WordPress.org support forum if applicable.
  * Service provided by: WordPress.org
  * Privacy Policy: https://wordpress.org/about/privacy/
  * Terms of Service: https://wordpress.org/about/terms/

== Installation ==

1. Upload the `sflwa-system-email-wrapper` folder to the `/wp-content/plugins/` directory.
2. Activate the plugin through the **Plugins** screen in WordPress.
3. Configure your header, frame colors, footer tokens, and plugin opt-outs under **Settings -> Email Wrapper**.

== Frequently Asked Questions ==

= Does this plugin override my From email address or SMTP routing? =

No. It only wraps the email message body (and sets an HTML content type when wrapping), leaving headers, sender addresses, and SMTP delivery plugins intact.

= Why are site details evaluated dynamically instead of saved once? =

Using dynamic tokens like `{site_name}`, `{site_url}`, and `{year}` ensures emails always reflect your current site settings and year without needing manual updates.

== Changelog ==
=1.1.2=
* Fixed: Properly escaped inline JavaScript variables (website_url and _nonce) using esc_js() in the support handler script.
* Fixed: Resolved double-escaping on admin support page URLs by sanitizing slug parameters prior to late esc_url() output.

= 1.1.1 =
* Documented external services (optional plugin registration and WordPress.org directory checks) with privacy and terms links in `readme.txt`.
* Updated internationalization calls in `sflwa-support-handler.php` to use literal strings and text domain for translation parsers.
* Bumped shared support handler to `2.0.8`.

= 1.1 =
* Updated default container width to 800px (with responsive scaling and support up to 1000px).
* Extracted inner `<body>` markup when wrapping full HTML documents (such as form notifications) and added a double-wrap guard marker.
* Filtered the Plugin Opt-Outs list to mail-capable plugins, excluded SMTP router plugins and self-selection, and moved opt-outs to a dedicated admin tab.
* Added horizontal header display options, WordPress color pickers for header, frame, and text colors, and live preview updates.

= 1.0 =
* Initial release of SFLWA System Email Wrapper targeting WordPress 7.1 and PHP 8.3 under WordPress Coding Standards.
* Added `wp_mail` body-wrapping coordinator, mail-capable plugin detection, dynamic site token rendering, and Settings -> Email Wrapper admin screen.

== Upgrade Notice ==

= 1.1.1 =
Adds external service disclosures in `readme.txt` and internationalization/support handler fixes (`2.0.8`).