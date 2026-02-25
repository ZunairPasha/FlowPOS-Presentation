# FlowPOS Candidate Briefing Presentation

## Quick Start
Open `index.html` in Chrome and press F11 for full-screen.

## Structure
```
├── index.html              # Main presentation (10 slides, scroll-based)
├── images/                 # All product screenshots & client logos
│   ├── login.jpg          # EPOS login screen
│   ├── dashboard.jpg      # EPOS dashboard
│   ├── menu.jpg           # Menu & categories
│   ├── customise.jpg      # Product customisation
│   ├── tables.jpg         # Table management
│   ├── pay_methods.jpg    # Payment methods
│   ├── split_pay.jpg      # Split payments
│   ├── orders.jpg         # Live orders
│   ├── sales.jpg          # Sales analytics
│   ├── card_reader.jpg    # Card reader pairing
│   ├── sync.jpg           # Cloud sync
│   ├── dash_dark.jpg      # Online dashboard (dark)
│   ├── dash_light.jpg     # Online dashboard (light)
│   ├── web_login.jpg      # Web login page
│   ├── signup.jpg         # Sign up flow
│   ├── branding_setup.jpg # Brand customisation
│   ├── prod_list.jpg      # Product list view
│   ├── prod_grid2.jpg     # Product grid view
│   ├── product_stats.jpg  # Product analytics
│   ├── add_product.jpg    # Add product flow
│   ├── order_detail.jpg   # Order management
│   ├── permissions.jpg    # User permissions
│   ├── logo_*.jpg         # Client logos (10)
│   └── ...                # Additional EPOS screenshots
├── image-manifest.json     # Image inventory with sizes
└── README.md
```

## Brand
- **Primary Purple:** `#7720B8`
- **Light Purple:** `#A855F7`
- **Coral:** `#E57B61`
- **Green:** `#34C180`
- **Dark:** `#13131B`
- **Heading Font:** Sora (Google Fonts)
- **Body Font:** DM Sans (Google Fonts)

## Slides
0. Hero — headline + 3 role pills
1. Products — 6 service cards
2. Trusted By — 10 client logos (100+ merchants)
3. Cloud EPOS — live product showcase
4. Online Dashboard — merchant back-office
5. Numbers — 200 merchants, £5M volume, 15K target, £3-5M raise
6. Growth — 4-phase regional rollout timeline
7. Roles — COO, Sales Director, RSM
8. Process — 100-Day Plan, evaluation criteria, org chart, regions
9. CTA — zayn@flowpos.co.uk / 07981 904 656

## Notes for Dev Team
- All CSS is in a single `<style>` block with clearly labelled sections
- CSS uses BEM-ish class names (readable, not minified)
- CSS variables defined in `:root` for easy theme changes
- Nav dots use IntersectionObserver for scroll tracking
- Images are original resolution — swap for higher-res if available
- Deadline and location placeholders marked with `[Insert Date]` and `[Insert Location]`
- No build tools or dependencies required — pure HTML/CSS/JS
