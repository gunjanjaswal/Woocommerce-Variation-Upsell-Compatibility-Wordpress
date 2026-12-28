<div align="center">

# 🛒 WooCommerce Variation Upsell Compatibility

### Make Variation Swatches and Checkout Upsell Funnel play nicely — RTL &amp; Hebrew included

[![WordPress](https://img.shields.io/badge/WordPress-5.0%2B-21759b?logo=wordpress&logoColor=white)](https://wordpress.org)
[![WooCommerce](https://img.shields.io/badge/WooCommerce-4.0%2B-96588a?logo=woocommerce&logoColor=white)](https://woocommerce.com)
[![PHP](https://img.shields.io/badge/PHP-7.0%2B-777bb4?logo=php&logoColor=white)](https://www.php.net)
[![Version](https://img.shields.io/badge/version-1.0.10-blue)](https://github.com/gunjanjaswal/Woocommerce-Variation-Upsell-Compatibility-Wordpress/releases)
[![License](https://img.shields.io/badge/License-GPL--2.0%2B-success)](https://www.gnu.org/licenses/gpl-2.0.html)
[![RTL](https://img.shields.io/badge/RTL-Hebrew%20ready-orange)](#-hebrew--rtl-support)
[![Author](https://img.shields.io/badge/by-Gunjan%20Jaswal-9333ea)](https://www.gunjanjaswal.me)
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/gunjanjaswal)

</div>

---

A WordPress plugin that fixes the compatibility gaps between **WooCommerce Variation Swatches** and the **WooCommerce Checkout Upsell Funnel**, so variation products work correctly inside upsell popups — on standard *and* RTL stores, with dedicated Hebrew RTL handling.

## 📑 Table of Contents

- [The Problem](#-the-problem)
- [Features](#-features)
- [Requirements](#-requirements)
- [Installation](#-installation)
- [How It Works](#%EF%B8%8F-how-it-works)
- [Hebrew / RTL Support](#-hebrew--rtl-support)
- [Troubleshooting](#-troubleshooting)
- [Changelog](#-changelog)
- [License](#-license)
- [Support](#-support)

## ❗ The Problem

When a store uses variation swatches (radio / button / color / image) and an upsell funnel at checkout, the swatch selection and add-to-cart logic often break **inside the upsell popup** — customers can't pick a variation or add the product. On RTL stores (notably Hebrew), the layout and click handling break further. This plugin patches both.

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🌍 | **Universal Compatibility** | Works on both standard (LTR) and RTL stores. |
| 🔭 | **Dynamic Popup Detection** | Uses a `MutationObserver` to catch and fix popups added on the fly. |
| 🎛️ | **Variation Selection Fix** | All swatch types — radio, button, color, image — select correctly in upsell popups. |
| 🛒 | **Add-to-Cart Fix** | Restores add-to-cart for variation products inside upsells. |
| 🧩 | **Special Popup Structures** | Handles unusual radio-based variation swatch markup. |
| 🇮🇱 | **Hebrew RTL Support** | Specialized fixes for Hebrew right-to-left WooCommerce stores. |

## 📋 Requirements

- WordPress **5.0+**
- WooCommerce **4.0+** (tested up to 8.0)
- PHP **7.0+**
- WooCommerce **Variation Swatches** (Pro)
- WooCommerce **Checkout Upsell Funnel**

## 🚀 Installation

1. Upload the `variation-upsell-compatibility` folder to `/wp-content/plugins/`.
2. Activate the plugin from the **Plugins** menu in WordPress.
3. Done — there's nothing to configure. The plugin works automatically when both required plugins are active.

## ⚙️ How It Works

The plugin detects when both **Variation Swatches** and **Checkout Upsell Funnel** are active, then injects targeted JavaScript fixes so they cooperate inside upsell popups.

Key components:

- **`js/variation-upsell-fix.js`** — general compatibility fixes for variation upsells on all stores.
- **`js/hebrew-rtl-fix.js`** — specialized fixes for Hebrew RTL stores, covering every swatch type.

## 🇮🇱 Hebrew / RTL Support

The Hebrew RTL fix provides dedicated handling for:

- **Radio Button Swatches** — keeps radio inputs visible and selectable.
- **Button Swatches** — fixes selection state and click handling.
- **Color Swatches** — restores selection and visual feedback.
- **Image Swatches** — maintains selection state and click handling.
- **Select Dropdowns** — correctly updates the hidden `<select>` elements.

Every variation type gets optimized click handling and immediate visual feedback for a smooth RTL checkout experience.

## 🩺 Troubleshooting

1. Open your browser console and check for JavaScript errors.
2. Confirm both required plugins are active and updated to their latest versions.
3. Verify your theme is WooCommerce-compatible.

## 📝 Changelog

### 1.0.10

- Fix: one click on Add to cart in an upsell popup could send several requests, some for the wrong product. It now sends one.
- Removed the duplicate scripts that caused it.

### 1.0.9
- Fixed the "How it works" link in the README's table of contents. No plugin changes.

### 1.0.8
- Fixed a critical syntax error in the Hebrew RTL fix script.
- Improved `MutationObserver` setup with proper error handling.
- Enhanced product-ID detection in dynamic upsell popups.
- Added support for special popup structures with radio-based variation swatches.

### 1.0.0
- Initial release.

## 📄 License

Licensed under the **GPL v2 or later** — see [gnu.org/licenses/gpl-2.0.html](https://www.gnu.org/licenses/gpl-2.0.html).

## 👨‍💻 Author

**Gunjan Jaswal** — [www.gunjanjaswal.me](https://www.gunjanjaswal.me) — [hello@gunjanjaswal.me](mailto:hello@gunjanjaswal.me)

## ☕ Support

If this plugin saved your checkout flow, consider supporting development on Ko-fi:

<div align="center">

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/gunjanjaswal)

</div>
