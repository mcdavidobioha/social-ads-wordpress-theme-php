# Social Ads Limited WordPress Theme

A site-specific WordPress theme for Social Ads Limited, with custom home, About, and Careers templates. It uses Advanced Custom Fields (ACF) for site settings and page content.

![Existing preview of the Social Ads Limited WordPress theme](screenshot.png)

## Preview locally

1. Copy the theme into a test site's `wp-content/themes/` directory and activate **Social Ads Limited**.
2. Check that ACF's options-page support is available; the theme loads the bundled ACF code under `inc/acf/`.
3. In ACF, sync the field groups from [`acf-json/`](acf-json/). Create sample pages and fill in their fields before previewing.

See [`front-page.php`](front-page.php), [`page-about.php`](page-about.php), and [`page-careers.php`](page-careers.php) for the main page templates.

**Status:** Legacy client theme. The WordPress metadata records testing through 6.0 and credits Sunday Johnson and the Twenty Twenty-Two foundation. See [`LICENSE`](LICENSE) for the repository's license file.
