# Mage2Expert Coupon Code Generator – Hyvä Compatibility

Makes [Mage2Expert Coupon Code Generator](https://magentoexpert.co.in/extensions/coupon-generator.html) work on stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features: generator rules, code formats, coupons issued on
registration, newsletter sign-up and orders, coupon emails, the admin grid, REST API and settings. On Hyvä the
base module's "My Coupons" customer account page uses Luma table styles, which Hyvä does not ship, so the
table has no layout. This module renders that page with Hyvä's account table styles.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Coupon Code Generator](https://magentoexpert.co.in/extensions/coupon-generator.html) (`mage2expert/module-coupon-generator`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-coupon-generator
bin/magento setup:upgrade
bin/magento hyva:config:generate
cd app/design/frontend/<Vendor>/<theme>/web/tailwind && npm run build
bin/magento cache:flush
```

## What it supports on Hyvä

- **My Account → My Coupons**: coupon code, rule name, discount, expiry date, uses left and status
  (active coupons highlighted), same data and order as the base module, including inactive coupons when
  "Include Used, Expired and Deactivated Coupons" is enabled
- Responsive: on small screens the discount, expiry and uses left are shown under the code
- The "My Coupons" account navigation link (already works with Hyvä's account navigation)

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
