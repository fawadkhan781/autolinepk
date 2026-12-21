# AUTOLINE.PK

An automotive marketplace built in custom PHP and MySQL, without a framework.
University final-year project (2022–23).

## What it does

**Storefront**
- Browse by category: cars, bikes, buses, trucks, body parts, engine parts and accessories
- Product pages with details
- User accounts: sign up, log in, account page
- Checkout and order confirmation

**Admin panel**
- Dashboard
- Products: add, edit, out-of-stock list
- Orders and order details
- Reports
- Users
- Settings: categories, subcategories, vehicle models, home slider, order statuses and theme options

## Tech stack
PHP · MySQL · JavaScript · AJAX · HTML · CSS

## Project structure
```
index.php, single-product.php, checkout.php, account.php   storefront pages
page/                                                     category pages
include/                                                  header, footer, AJAX handlers, database connection
admin/                                                    admin panel (dashboard, products, orders, reports, settings)
assets/                                                   styles, scripts and images
```

## Run it locally
1. Install XAMPP, WAMP or any PHP + MySQL server.
2. Copy the project into your web root (for example `htdocs/autolinepk`).
3. Create a MySQL database.
4. Set your database name, user and password in `include/dbcon.php` and `admin/includes/dbcon.php`.
5. Open `http://localhost/autolinepk` in your browser.

## Author
**Fawad Khan**, Full-Stack Web & AI Engineer
Portfolio and case studies: [fawadkhan.dev](https://www.fawadkhan.dev)
