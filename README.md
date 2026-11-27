# Marketplace

Static HTML/SCSS front-end templates for a multi-vendor marketplace. Buyers browse and purchase from seller stores, sellers manage products and orders, and promoters list shows or events. These are front-end only: no back end, and the data on the pages is placeholder content.

## Pages

About 40 pages, written as Twig templates in `html/templates/` and pre-rendered to plain HTML in `html/`:

- **Buy**: home, category listing, product detail, seller store, store map
- **Checkout**: cart, multi-step checkout (customer, shipping, payment), confirmation
- **Sell**: become a seller, seller landing page
- **Seller dashboard**: overview, products (list/add/edit), orders, transactions, reviews, profile
- **Shows**: browse, detail, promoter page
- **User account**: profile, addresses, orders, wishlist, compare, reviews, downloadable products
- **Auth**: sign in, sign up, password reset, 404

Shared parts (header variants, footer, modals, product cards, checkout steps and so on) are Twig includes in `html/templates/blocks/`.

## Stack

- Twig templates, rendered to HTML with `gulp-twig`
- SCSS on top of a custom Bootstrap build, split into `base/`, `components/`, `blocks/` and `helpers/` partials
- jQuery, FlexSlider, Bootstrap JS and Font Awesome, loaded from CDNs
- `js/main.js`: small jQuery behaviours (search toggle, mobile navigation)

## Viewing

Open any file in `html/` in a browser. `html/index-pages.html` links to every page. The compiled stylesheet is committed as `css/style.css`.

## Building

There are two Gulp configurations:

- `_gulpfile.js` renders Twig to HTML, compiles SCSS, minifies and watches (Gulp 3-style tasks).
- `gulpfile.js` compiles SCSS and runs BrowserSync (Gulp 4-style).

`package.json` does not list these dependencies yet. Before you can rebuild, add Gulp, the plugins each file `require`s, and Bootstrap (the SCSS imports it from `node_modules`).

## Structure

```
html/templates/   Twig sources (pages + blocks/)
html/             rendered HTML pages
scss/             SCSS sources (style.scss entry point)
css/              compiled CSS
js/main.js        site scripts
images/           placeholder product images and logos
```
