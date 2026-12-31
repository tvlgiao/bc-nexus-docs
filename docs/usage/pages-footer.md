# Pages, blog and footer

## Custom page layouts

Three layouts ship with the theme. Two are for **web pages** and one for a
**category**; they are not interchangeable.

| Layout | Applies to | Use |
|---|---|---|
| `nexus-shop-by-category` | Web page | A grid of every category with its image |
| `nexus-size-guide` | Web page | Size tables that read well on phones |
| `nexus-flash-sale` | Category | Discounted products with the countdown |

- **Web page:** **Storefront › Web pages**, edit the page, choose the layout
  under *Template layout file*.
- **Flash sale:** create a category such as *Sale*, add your discounted products,
  then set its *Template layout file* to `nexus-flash-sale` in
  **Products › Product categories**.

## Category pages

The banner at the top of a category shows the category image, name, description
and product count. Write a one-line description for each category in
**Products › Product categories**; without one the banner shows only the name.

## Blog

- **Blog page › Posts per page** sets 6, 9 or 12 posts per page.
- Tags on your posts become filter chips above the list.
- Two Page Builder regions let you add content: `blog_below_content` under the
  post list and `blog_post_below_content` under each post.

## Contact page

Theme Styles › **Contact page** holds your support email, phone and opening
hours. All three are empty when you apply the theme. The email and phone each
show beside the contact form once you fill them in, and the hours show under
the phone, so they need a phone number. The email and phone also show in the
footer. The `contact_below_form` region under the
form suits an FAQ.

## Footer

- The link columns are the global regions `footer_column_1--global` to
  `footer_column_3--global`. Place a widget once and it shows on every page.
- `footer_brand--global` holds the short text under your logo, and
  `footer_bottom--global` the strip at the very bottom.
- Under the logo, with icons: the support email and phone from Theme Styles ›
  **Contact page**, and the store address from **Settings › Store profile**.
  Each one shows only when it is filled in.
- Social icons come from **Storefront › Social media links**. Facebook, X,
  Instagram, YouTube, Pinterest, LinkedIn and TikTok get their own icon.
- The copyright line uses the current year and your store name.

## Dark and light mode

Shoppers switch mode with the button in the top bar, and the choice is kept on
their device. **Theme colors › Default color mode** sets what a first-time
visitor sees. The colour settings marked "(dark mode)" style dark mode; light mode
uses the light palette built into the selected style, and only *Brand color for text
(light mode)* changes it. After changing a colour, check both modes for readable text.
