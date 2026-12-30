# Set up the homepage

The homepage is a stack of blocks. Theme Styles › **Homepage** switches them on
and off, and Page Builder holds their content. A block you switch off leaves no
gap.

## Hero

The hero shows **every slide of your carousel** (**Storefront › Home page
carousel**). Set each slide's image, heading, text, button label and link there,
and drag the slides into the order you want. With two or more slides the hero
changes slide on its own and shows a slide counter, previous and next buttons
and a pause button. With one slide it stays still.

- **Image:** at least 1920 × 1080, landscape, subject right of centre. The theme
  darkens the left side so the heading stays readable. On very wide screens the
  whole image is shown and its left edge fades into the background.
- **Highlighted word:** wrap a word in asterisks, for example `Fuel *your* game`.
  It shows in your brand colour.

Settings in Theme Styles › Homepage › *Hero*:

| Setting | Effect |
|---|---|
| Show hero | Shows or hides the hero |
| Show carousel slides in the hero | Off ignores the carousel and uses the fallback heading, description and button below |
| Hero side panel | What sits beside the hero: Stats, Quote, Gallery or First featured product (see below) |
| Small line above the hero heading | For example *New season*. Empty hides it |
| Second hero button label / link | An outlined button next to each slide's button. Empty hides it |
| Hero heading / description / button (used when the carousel is empty) | A working hero before you add any slide |
| Hero heading color / Hero description color | Text colours over the hero image |

The row of sport links under the buttons is a widget in the `home_hero_links`
region. Edit or delete it in Page Builder.

### Hero side panel

| Choice | Shows | Content comes from |
|---|---|---|
| Stats | Three figures | Page Builder region `home_hero_stats` |
| Quote | An athlete quote | Page Builder region `home_hero_quote` |
| Gallery | A photo grid | Page Builder region `home_hero_gallery` |
| First featured product | Your first featured product | Nothing to set up |

An empty region hides the panel, and the hero copy then takes the full width.

## Flash sale strip

A strip in your brand colour with a countdown and a button. It needs both of
these, in Theme Styles › Homepage › *Homepage sections*:

- **Show flash sale** switched on. It is on for Track and Velo and off for Trail
  and Flow.
- **Flash sale deadline**: a date and time such as `2027-06-30T23:59:59`. The
  theme ships with it empty, so no variation shows the strip until you set one.

**Restart the countdown every (days)** decides what happens after the deadline:

- **Off** (the default): the countdown disappears once the deadline has passed.
  The strip itself goes away when the `home_flash_sale` region is empty too;
  otherwise switch off *Show flash sale* when the sale ends.
- **1 to 30 days:** the countdown starts again after the deadline and always
  counts down to the end of the current cycle, for a sale that runs every week,
  for example. Set the deadline to the end of the first cycle.

The label, heading and button are a widget in the `home_flash_sale` region.

## Product sections

Settings in Theme Styles › Homepage › *Homepage sections*:

| Setting | Effect |
|---|---|
| Show featured products | Products you marked *Featured* in the catalog |
| Featured products: small line / heading / View all link | The text above that section. An empty heading shows *Featured Products*; an empty link hides *View all* |
| Show new arrivals | Your newest products |
| New arrivals: small line / heading / View all link | The text above that section |

A third row, **Best Sellers**, follows the new arrivals. It lists your
best-selling products from your store's orders, so a new store shows none until
orders come in. It has no switch or heading setting.

The number of products in each of the three sections is set in Theme Styles ›
Homepage › *Products*: **Number of featured products**, **Number of most popular
products** (the Best Sellers row) and **Number of new products**, each from 1 to
12. *Disable* hides that section.

## Other blocks

| Block | Switch | Content |
|---|---|---|
| Trust bar (shipping, returns, secure checkout) | Show trust bar | Widget in `home_trust_bar` |
| Sport links strip | — | Widget in `home_below_trust` |
| Brand strip | Show brands | Widget in `home_brand_strip` |
| From the blog | — | Your three latest blog posts |
| Shop the look | — | Photo grid widget in `home_social_grid`; the follow button links to your Instagram profile, or to your first social network if you have no Instagram link |
| Newsletter | Show newsletter | BigCommerce newsletter sign-up. It also needs the newsletter turned on in your store settings |

## Free-shipping progress bar

The bar is on the **cart page**. Set **Free shipping threshold** in Theme Styles
› Products › *Cart*: the cart total at which shipping becomes free, as a plain
number in your default currency. The bar counts down to it. Empty, the default,
hides the bar, and it also hides for shoppers who pick another currency. Keep the
number in line with your real shipping rules in **Settings › Shipping**.

The cart drawer has no progress bar. To show a shipping message there, place a
widget in the `cart_drawer_shipping--global` region.

## Top bar

The strip above the header, set in Theme Styles › **Header and footer** ›
*Top bar*: a message, an optional link text and the link URL. The message and
the link URL are empty by default; the message shows once you type one, and the
link once it has a URL.

Avoid a fixed amount in the message (for example "Free shipping over 150")
unless it matches your real free-shipping rule and currency. The right side of
the top bar holds the currency picker (shown when the store has two or more
currencies) and the dark/light switch.

## Menu

The header menu is your category tree. Top-level categories are the menu items.
Hovering one opens a mega menu: each second-level category is a column title and
its third-level categories are the links below. The `header_mega_feature--global`
region adds a promo tile to the mega menu.

From the keyboard, Tab moves between the top-level items. Enter, Space or the
Down arrow opens an item's mega menu, Enter on an open item goes to its category
page, and Esc closes the menu.
