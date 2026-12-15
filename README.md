# The Splash Shop Settings

Companion plugin for **The Splash Shop**, a Malaysian WooCommerce store for pool supplies. It adds the store's Elementor widgets, a settings page, and admin tools. It is built to work with the [The Splash Shop theme](https://github.com/AquariusSPoolsDev/TheSplashShop-Tailwind-Woocommerce), which styles the widgets.

## Requirements

- WordPress 6.0+
- PHP 8.0+
- WooCommerce
- Elementor (free)
- YITH WooCommerce Wishlist

## What's inside

### Elementor widgets

All 18 widgets appear in **The Splash Shop** group in the Elementor panel. Full-width widgets share a **Section Style** control for background and top/bottom borders.

| Widget | Description |
|---|---|
| **Hero Carousel** | Full-width slideshow with heading, subheading, button and background image per slide |
| **Hero Carousel Simple** | Single hero with heading, subheading, buttons and a blurred background image |
| **Brand Logos** | Logo strip with a grayscale-to-colour hover |
| **Category Grid** | WooCommerce category grid with image, label and link |
| **USP Bar** | Row of selling points (icon + label) |
| **Products Carousel** | Product carousel by featured, sale, new arrivals, category, tag or hand-picked IDs |
| **Product Spotlight** | One featured product with image, details and button |
| **Promo Banner** | Full-width promotional banner with background image, heading and button |
| **Testimonials Carousel** | Customer reviews with star rating, quote and author |
| **Blog Posts Grid** | Latest posts in a grid, with a View all link |
| **New Membership Benefit** | Membership benefits section |
| **FAQ Accordion** | Questions and answers that expand in place |
| **Contact Section** | Contact block with main and extra contacts over a background image |
| **Contact Options** | List of contact methods |
| **Contact Quick Menu** | Quick links to contact methods |
| **Heading** | Heading with text transform options |
| **Paragraph** | Text block |
| **Divider** | Horizontal divider |

### Admin

- **The Splash Shop** settings page: shop name, phone number and email.
- **Customer Pool Profiles** tab, on the same settings page, listing the pool profiles customers save in My Account.
- **Products list:** Status pill column, richer Stock column, expandable variant rows; Tags, Brands and Date columns hidden.
- **Users list:** Display Name column and a sortable Role column.
- **Product video:** add a YouTube, Vimeo or Media Library video to a product; it plays in the product gallery.

## Installation

1. Upload the zip with **Plugins → Add New → Upload Plugin**.
2. The plugin folder must be named **`SplashShop-WC-Theme-Settings`**. When updating, choose **Replace current with uploaded** so you don't end up with two copies.
3. Activate the plugin. The widgets appear in Elementor straight away.
4. After updating widget markup, clear Elementor's cache: **Elementor → Tools → Regenerate CSS & Data**.

### Building the zip

On Windows, build from the repo root with line-ending conversion turned off:

```bash
git -c core.autocrlf=false archive --format=zip --prefix=SplashShop-WC-Theme-Settings/ -o SplashShop-WC-Theme-Settings-<version>.zip HEAD
```

Only committed files are packed, so commit first.

## Development

The widget markup is in `widgets/`, and its styling is in the theme's Tailwind files. The plugin's own CSS and JS in `assets/` cover the admin screens and the product video player.

- **Text domain:** `shopchop-theme-settings`
- **Prefix:** `ShopChop_` (classes), `shopchop_` (functions and hooks)

## Versioning

Before launch the plugin is numbered `1.0.0-beta-N`. Git tags `v1.0.0-beta-1` to `v1.0.0-beta-12` mark the earlier 1.0.0–1.8.0 releases. The launch release will be `1.0.0`.

The version is set in two places in `shopchop-theme-settings.php` that must match: the `Version:` header and `SHOPCHOP_SETTINGS_VERSION`.
