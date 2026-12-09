# Soma Rodents Website

Official static website for **Soma Rodents** (Klang, Selangor), showcasing live and frozen reptile feeder rodents, size charts, price lists, delivery options, and ordering policies.

## Project Structure

```text
SOMA/
├── assets/                          # Logos, favicons, and product/banner images
├── css/                             # Global and page-specific stylesheets
│   ├── global.css                   # Shared layout, sidebar navigation, hero banner, and footer styles
│   ├── about-us.css
│   ├── contact-us.css
│   └── terms-conditions.css
├── js/                              # Client-side scripts
├── index.html                       # Home page
├── mice.html                        # Mice feeder catalog
├── rat.html                         # Rat feeder catalog
├── african-soft-fur.html            # African Soft Fur (ASF) feeder catalog
├── rodents-size-chart.html          # Feeder size & weight reference chart
├── price-list.html                  # Current pricing table
├── customer-purchased-history.html  # Customer order history showcase
├── terms-conditions.html            # Order, deposit, payment, and delivery terms
├── contact-us.html                  # Delivery options, location links, and WhatsApp/social contacts
└── about-us.html                    # Brand overview and quality standards

```

Features
- Responsive Sidebar Navigation: Fixed desktop sidebar with collapsible Rodents submenu and mobile slide-out drawer.
- Product & Reference Pages: Dedicated pages for Mice, Rats, African Soft Fur rodents, size charts, and price lists.
- Direct Ordering & Navigation: Integrated links for WhatsApp (somarodents.wasap.my), Telegram, Facebook, Instagram, Waze, and Google Maps.
- Zero Build Dependencies: Built with semantic HTML5, modular CSS (@import url('global.css')), and vanilla JavaScript.

Local Development
1. Clone the repository:

git clone [https://github.com/ahcode2001/soma-rodents.git](https://github.com/ahcode2001/soma-rodents.git)
cd soma-rodents
1. Open index.html directly in a browser or launch with the Live Server extension in VS Code.

Deployment
GitHub Pages
1. Push the repository to GitHub (main branch).
2. Go to Settings > Pages.
3. Under Source, choose Deploy from a branch, select main and / (root), then click Save.

Updating Content
Bash
git add .
git commit -m "Update site content"
git push

Contact & Location
- Location: 12, Lintang Sungai 5, Taman Teluk Pulai Indah, 41000 Klang, Selangor
- WhatsApp: +60 12-697 2145 (somarodents.wasap.my)
