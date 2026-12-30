# Page Builder regions

Nexus Sports gives you **48 regions**, 12 of them global: places on the
storefront where you can drop Page Builder widgets (text, images, banners,
buttons, HTML) without editing code.

1. Go to **Storefront › Themes** and click **Customize** on your current theme.
   Page Builder opens.
2. Pick the page from the **Page** menu at the top left.
3. Drag a widget from the left panel onto a dashed *Drag and drop widgets here* box.
4. **Publish**.

An empty region takes no space on the live store, so you can leave any of them
empty.

!!! info "Global regions"
    Regions whose name ends in `--global` sit in the header, menus, footer or
    cart drawer. A widget placed in one shows **on every page at once**: build your
    footer once, not once per page type.

## Every page (global)

| Region | Where |
|---|---|
| `header_navigation_bottom--global` | Full-width strip right under the header |
| `header_bottom--global` | A second full-width strip under that one |
| `header_mega_feature--global` | Promo tile inside the mega menu |
| `header_quick_search_popular--global` | "Popular searches" tags in the search panel |
| `mobile_nav_featured--global` | Block at the bottom of the mobile menu, for example a few best sellers |
| `cart_drawer_shipping--global` | Shipping note inside the cart drawer, for example your free-shipping offer |
| `footer_brand--global` | Short text under the footer logo |
| `footer_column_1--global` | First footer link column |
| `footer_column_2--global` | Second footer link column |
| `footer_column_3--global` | Third footer link column |
| `footer_bottom--global` | Strip at the very bottom |
| `ssl_site_seal--global` | Security or trust seal under the footer's bottom strip |

## Homepage

| Region | Where |
|---|---|
| `home_below_carousel` | Directly under the hero. Widgets you placed here under Cornerstone keep showing |
| `home_hero_links` | Sport links under the hero buttons |
| `home_hero_stats` | Three figures beside the hero (side panel *Stats*) |
| `home_hero_quote` | Quote beside the hero (side panel *Quote*) |
| `home_hero_gallery` | Photos beside the hero (side panel *Gallery*) |
| `home_below_menu` | Under the hero |
| `home_flash_sale` | Label, heading and button of the flash sale strip |
| `home_trust_bar` | Shipping, returns and checkout promises |
| `home_below_trust` | Sport icon strip |
| `home_below_featured_products` | After the featured products |
| `home_below_new_products` | After the new arrivals (the two banners in the demo) |
| `home_below_top_products` | After the Best Sellers row |
| `home_brand_strip` | Brand names strip |
| `home_below_brands` | After the brand strip |
| `home_social_grid` | Shop-the-look photo grid |
| `home_above_newsletter` | Above the newsletter sign-up |

## Category, brand and search

| Region | Where |
|---|---|
| `category_below_header` | Under the category banner |
| `category_below_content` | Under the product grid |
| `brand_below_header` | Under the brand banner |
| `brand_below_content` | Under the brand's products |
| `brands_below_header` | Top of the all-brands page |
| `brands_below_content` | Bottom of the all-brands page |
| `search_above_content` | Above the search results |
| `search_below_content` | Under the search results |

## Product page

| Region | Where |
|---|---|
| `product_below_price` | Under the price |
| `product_above_quantity` | Under the options, right above the quantity and buy button |
| `product_trust_badges` | Promises under the buy button |
| `product_size_guide` | Content of the *Size guide* pop-up; empty hides the button |
| `product_below_content` | Under the description tabs |
| `product_above_related` | Above the related products |

## Cart, content pages and blog

| Region | Where |
|---|---|
| `cart_below_totals` | Under the cart totals |
| `cart_suggestions` | Product suggestions on the cart page |
| `page_builder_content` | Body of a web page |
| `contact_below_form` | Under the contact form |
| `blog_below_content` | Under the blog post list |
| `blog_post_below_content` | Under each blog post |

## Cornerstone regions not shown

The theme files still hold two region names from Cornerstone that Nexus pages
never display, so Page Builder does not offer them: `header_bottom` (in
Cornerstone's header, which Nexus replaces; use `header_bottom--global`) and
`product_item_below_price` (Cornerstone's product card, which Nexus replaces).
