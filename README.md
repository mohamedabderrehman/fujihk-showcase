# FUJI Group — Fujihk Platform

**Engineering storefront, customer mobile app and FUJI ADMIN**

**Public website · Two unpublished mobile apps · Private application source**

[Live storefront](https://fujihk.net/) · [Portfolio case study](https://mohamedabderrehmane.netlify.app/projects/fujihk/) · [العربية](README.ar.md)

![FUJI Group public storefront](docs/images/00-home.jpg)

FUJI is a connected product and operations platform: a public engineering catalogue, a customer shopping and services app, a staff administration app, and a private web super-admin panel. The mobile apps use Expo, React Native and TypeScript and share the platform API.

## The two mobile apps

### FUJI customer app

The customer app brings product search and discovery, product details, wishlist, cart, checkout and order history into a mobile workflow. It also connects customers with company and projects information, quotation requests, inspection checklists, logistics tracking, manuals, events and support.

### FUJI ADMIN

The separate staff app provides a permission-aware dashboard for selected operations: product editing and bulk entry, image upload, brand/category management, customer controls, shipments, manuals, expo schedule, settings and scoped sub-admin access. Available modules depend on the signed-in administrator’s configured permissions.

> Neither mobile app has been published on Google Play or the Apple App Store. This is a project showcase, not a store listing or app download.

## Web and mobile architecture

- Public storefront: catalogue discovery, product details, cart and customer entry points.
- FUJI customer app: Expo/React Native client for shopping and customer services.
- FUJI ADMIN: separate Expo/React Native client for staff operations.
- Private web administration: broader super-admin workflows.
- Shared API and business records connect the applications.

See the [architecture diagram](docs/architecture.svg), [mobile-app case study](docs/mobile-apps.md), [gallery](docs/gallery.md) and [full case study](docs/case-study.md). The source code and internal administration are private. The gallery includes public website captures and actual Android screenshots of the customer app.

## Public website gallery

- [Home](docs/images/00-home.jpg)
- [Catalogue](docs/images/catalogue.jpg)
- [Product detail](docs/images/product-detail.jpg)

## Actual Android customer app screenshots

These are actual screenshots supplied by the project owner from the running FUJI customer app on Android, reviewed on December 5, 2026. The original images are used without generated artwork or visual reconstruction. The account/profile screenshot is omitted because it contains personal contact details. No runtime screenshots of FUJI ADMIN were supplied.

### Shopping catalogue

<img src="docs/images/customer-android-catalogue.jpg" alt="FUJI — Shopping catalogue" width="292" height="640">

### Product details and quantity controls

<img src="docs/images/customer-android-product.jpg" alt="FUJI — Product details and quantity controls" width="292" height="640">

### Quotation request forms

<img src="docs/images/customer-android-quotation.jpg" alt="FUJI — Quotation request forms" width="292" height="640">

### Manual library

<img src="docs/images/customer-android-manuals.jpg" alt="FUJI — Manual library" width="292" height="640">

[View all 12 app screenshots](docs/gallery.md)

## Status and scope

The public website is available at [fujihk.net](https://fujihk.net/). Both mobile apps are showcase-only at this time and do not have public installation links. Website images show the public storefront; mobile images show the running customer app in the owner-provided Android screenshots. Private customer, staff, order and admin records are not included.

## License and attribution

This repository is a documentation-only case study under the included MIT license. FUJI Group names, marks and product imagery remain their respective owners’ property. See [third-party notices](THIRD_PARTY_NOTICES.md).
