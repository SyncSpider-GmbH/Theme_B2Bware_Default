# Changelog

## 2026-12-08 (3)

- Category pages that list subcategories: below `desktop:` the category list sits behind a "Filters"
  button and opens in the same dialog as on product listings, instead of standing open above the
  subcategory tiles (it took a full phone screen).

## 2026-12-08 (2)

- Builder pages on phones: below 640 px sections drop their own side padding, so content lines up
  with the 12 px page margin instead of sitting 36 px from the edge; sections with a background colour
  run edge to edge and keep the margin inside.

## 2026-12-08

- Phones: page side margins 12 px instead of 16 px below `sm:` (header bar, topbar, mobile search,
  main, footer: `px-3 sm:px-4`), so content and product images use more of the screen width.
- Category overview: category images fill their square tile (`object-cover` instead of
  `object-contain`), like the product cards and the product gallery already do.
- Builder pages: a section with a single text widget grows with its text (no clipped text on 320 px
  phones, no large empty gap above the footer on wider ones). Home page and multi-widget sections
  keep their fixed grid.

## 2026-11-27

- Search dropdown: without facet groups the results use the full panel width instead of the
  narrow facet column; result images fill their frame.
- Products and category toolbar: below `desktop:` the filters button, sort select and grid/list
  switch span the full width under the title (sort fills the middle) instead of hugging one side
  and overflowing on tablets.
- Header on phones: one row of icons (search, favorites, cart, log in, menu). The search field
  opens from the magnifier instead of taking its own full-width row; it stays open on a search
  results page. Log in is an icon below `md:` and the full button from `md:` up.
- Mobile menu: the hamburger opens a drawer with categories, content pages, account
  (log in / register or my account / favorites) and the store contact. The category bar shows
  from `md:` up.
- Category page on phones: filters sit behind a Filters button next to sort and grid/list view
  and open in a dialog (same as the all-products page) instead of filling the screen above the products.
- Product page gallery, its thumbnails and list-view product images fill their frame (cropped, centred).
- Breadcrumbs: labels go through the translations, so "Home" and "Categories" follow the store language.
- Product grid: images fill the tile (cropped, centred) instead of floating in white space,
  and phones show two products side by side (all products and category pages).
- Products and category pages: the side margin now matches the breadcrumb. The page wrapper
  no longer adds a second `px-4 py-6` on top of the layout padding.
- Product card: slightly tighter padding on phones (`p-3`, `sm:p-4`).

## 2026-11-26

- Product images sit on white everywhere: product cards (grid and list), the product
  gallery and the variant thumbnails use the card surface instead of the tinted one, so
  transparent PNGs and images in different aspect ratios look the same.

## 2026-11-15

- Product page: the gallery no longer stretches to the height of a long description. The main
  image stays square and at the top, on the card surface instead of the tinted one, and
  stays in view on tablet and desktop while the details scroll.

## 2026-11-14

- Header search: typing no longer reloads the product listing. It opens a suggestion panel
  under the field with product image, name, SKU, price and the filters that apply to the
  matches. The page changes only on Enter, on "Show all results" or on a click on a
  suggestion. Filters chosen in the panel are carried into the listing.
- New translation keys: `Search suggestions`, `Show all results`.

## 2026-11-13

- Product page: the product name renders as an `<h1>` on a full page load. The heading
  section is `product-title` (the `title` section stays the browser title).

## 2026-11-02

- New `product.purchase.fields` slot inside the product page's add-to-cart form and the variant table's
  bulk-add form, so modules can collect purchase-time options (engraving text, print positions).
- Product cards and the add-to-cart button show **Choose options** for products listed in
  `$configurationRequiredProductIds` instead of adding them directly.

## 2026-10-11

- New override points on cart, checkout, favorites, account, address, sign-in, category,
  guest-order, proposal, customer-selection and error pages, so a custom theme can replace one
  block of a page and keep receiving updates for the rest.
- Every theme now ships a README.md describing what it changes; it is shown on the theme's page
  in the store admin.
