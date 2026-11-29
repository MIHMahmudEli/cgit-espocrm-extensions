# CGIT EspoCRM Enterprise Extension Suite

[![EspoCRM Compatibility](https://img.shields.io/badge/EspoCRM-%3E%3D%208.0%20%7C%209.x%20%7C%2010.x-007ACC?style=for-the-badge&logo=php&logoColor=white)](https://www.espocrm.com/)
[![Release](https://img.shields.io/badge/Release-v1.0.3-success?style=for-the-badge&logo=github)](https://github.com/MIHMahmudEli/cgit-espocrm-extensions/releases)
[![PHP Compatibility](https://img.shields.io/badge/PHP-%3E%3D%208.1-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![License](https://img.shields.io/badge/License-CGIT%20Enterprise-blue?style=for-the-badge)](https://github.com/MIHMahmudEli/cgit-espocrm-extensions)

Welcome to the official distribution repository for the **CGIT EspoCRM Enterprise Extension Suite**. This directory contains pre-compiled, cryptographically verified, ready-to-install `.zip` packages compatible with the EspoCRM Administration Extension Manager.

---

## 📦 Available Extension Packages

This suite is available either as an **All-in-One Enterprise Bundle** or as **7 standalone modular extensions**:

| # | Package File | Size | Name | Key Purpose |
|:---:|:---|:---:|:---|:---|
| 👑 | **`espocrm-enterprise-custom-suite-1.0.0.zip`** | **339 KB** | **Enterprise Custom Suite (Bundle)** | **Recommended:** Installs the core custom suite in a single package *(upgrade Performance Analytics to `1.0.3` separately for the latest dashboard UI)*. |
| 1 | `espocrm-personalization-1.0.0.zip` | 34.7 KB | **Personalization & Branding** | Full white-labeling: logos, favicons, login view, navbar, notifications. |
| 2 | `espocrm-activity-monitor-1.0.0.zip` | 32.3 KB | **Activity Monitor** | Executive oversight dashboard, KPI counters, active users & diff tracking. |
| 3 | `espocrm-product-service-1.0.0.zip` | 105.5 KB | **Product & Service Catalogue** | Central product catalog (`CProductService`), pricing rules, stream isolation & entity links. |
| 4 | `espocrm-saas-subscriptions-1.0.0.zip` | 57.3 KB | **SaaS Subscriptions & Plans** | Recurring subscription plans, billing cycles, change audit & snapshotting. |
| 5 | `espocrm-web-push-notifications-1.0.0.zip` | 83.6 KB | **Web Push & Desktop Alerts** | Real-time browser push notifications (VAPID) & meeting alert reminders. |
| 6 | `espocrm-sales-productivity-pack-1.0.0.zip` | 16.6 KB | **Sales Productivity Pack** | Auto-lookup, calendar week cards, auto-invites & meeting quick-fills. |
| 7 | [`espocrm-performance-analytics-1.0.3.zip`](espocrm-performance-analytics-1.0.3.zip) | **45.7 KB** | **Performance Analytics** | 5-tab sales, product, employee & call analytics dashboard with MoM/YoY comparisons & CSV exports. |

> 💡 **Note:** For **Performance Analytics**, always install or upgrade to **`espocrm-performance-analytics-1.0.3.zip`** for the latest self-contained SVG charts, responsive mobile tables, and refined KPI queries.

---

## 🔍 Detailed Extension Breakdown

### 👑 Enterprise Custom Suite (`espocrm-enterprise-custom-suite-1.0.0.zip`)
* **What it is:** The unified release bundle containing the backend services, metadata, client views, and migration hooks of the enterprise extension modules merged into one package.
* **Who it's for:** Anyone setting up an EspoCRM instance that wants the full suite without managing individual package uploads. *(If you also want the latest `1.0.3` Performance Analytics UI, install `espocrm-performance-analytics-1.0.3.zip` afterward to upgrade the analytics module.)*

---

### 1. Personalization & White-Label Branding (`espocrm-personalization-1.0.0.zip`)
* **What it contains:**
  * **Brand Identity:** Replaces default EspoCRM branding with custom CGIT corporate identity.
  * **Custom Assets:** High-resolution assets in `client/custom/img/`:
    * `cgit-logo.png` & `cgit-logo-white.png` (navbar branding across light and dark themes).
    * `cgit-favicon.png` (browser tab icon).
    * `cgit-crm-logo.png` (login view and desktop notification badges).
  * **Views & Controllers:**
    * Custom `views/site/navbar.js` with responsive branding dimensions.
    * Custom `views/login.js` branding container.
    * Custom notification badge provider using the company logo.
  * **System Configuration:** Pre-configures `applicationName: "CGIT CRM"` in system metadata.

---

### 2. Activity Monitor & KPI Dashboard (`espocrm-activity-monitor-1.0.0.zip`)
* **Dashboard:** `/#ActivityMonitor`
* **What it contains:**
  * **Entities & Controllers:** `ActivityMonitor` scope with dedicated API endpoints (`/api/v1/ActivityMonitor`).
  * **Executive Dashboard:** Real-time KPI summaries:
    * Total system entities & operations counters.
    * Today's active user roster with last-seen timestamps and relative time formatting.
    * Detailed audit stream tracking `create`, `update`, and `delete` events across modules.
  * **Field Diff Inspector:** Visual badge indicators showing previous vs. updated field values.
  * **Access Control:** Integrated into EspoCRM role-based permissions (admin oversight view).

---

### 3. Product & Service Catalogue (`espocrm-product-service-1.0.0.zip`)
* **Catalogue:** `/#CProductService`
* **What it contains:**
  * **Core Entity:** `CProductService` entity supporting physical goods, digital products, consulting services, and subscription offerings.
  * **Fields & Attributes:** SKU, Unit Price, Cost, Currency, Active status, Tax rates, Category, and Stream tracking.
  * **Entity Integrations:** Automatic relationship fields linking Products to:
    * **Leads & Opportunities:** Associated product interest and opportunity amount calculation hooks.
    * **Calls & Meetings:** Product discussed during sales engagements.
  * **Relationship Stream Isolation:** Prevents stream cross-contamination between products and related activities.

---

### 4. SaaS Subscriptions & Recurring Plans (`espocrm-saas-subscriptions-1.0.0.zip`)
> ⚠️ **Prerequisite:** Requires `espocrm-product-service-1.0.0.zip` to be installed first (or install the All-in-One Suite).
* **What it contains:**
  * **Entities:**
    * `SaaSSubscription`: Tracks customer subscriptions, status (`Active`, `Past Due`, `Canceled`), renewal dates, MRR, and pricing snapshots.
    * `SaaSPlan`: Defines subscription tiers (Monthly, Quarterly, Annual, Enterprise).
  * **Audit History:** `SaaSSubscriptionHistory` entity automatically records plan upgrades, downgrades, price adjustments, and cancellation reasons.
  * **Price Snapshotting:** Locks contracted pricing at subscription creation time to safeguard historical billing against future catalog price changes.

---

### 5. Web Push & Desktop Notifications (`espocrm-web-push-notifications-1.0.0.zip`)
* **What it contains:**
  * **Service Worker:** Native `public/sw.js` supporting standard browser Push API and Notification API.
  * **VAPID Security:** Backend cryptographic engine (`WebPushNotificationService`) handling elliptic curve VAPID key exchange.
  * **Subscription Management:** Endpoints for registering, refreshing, and revoking browser push tokens.
  * **Automated Cron Jobs:** Scheduled jobs checking upcoming `Meeting` and `Call` records, dispatching instant desktop alerts to assigned users before scheduled start time.

---

### 6. Sales Productivity Pack (`espocrm-sales-productivity-pack-1.0.0.zip`)
* **What it contains:**
  * **Lead Quick-Lookup:** Wildcard and exact matching on lead phone numbers, corporate email domains, and website URLs to prevent duplicate leads.
  * **Call & Meeting Auto-Fill:** Automatically presets start/end timestamps to the next upcoming top-of-the-hour slot when creating records.
  * **Auto-Attendee Invites:** Pre-populates meeting attendees with the contact/lead from the parent record.
  * **Calendar Week Card UI:** Enhanced calendar view displaying structured agenda cards with status tags, duration, and direct dial buttons.

---

### 7. Performance Analytics (`espocrm-performance-analytics-1.0.3.zip`)
* **Dashboard:** `/#PerformanceAnalytics` *(positioned directly above Email in the navigation bar)*
* **What it contains:**
  * **Five Interactive Dashboard Tabs:**
    * **Executive Overview:** Realized sales, open pipeline & weighted projections, won deals, lead/call summaries, revenue trends, and top products.
    * **Sales Analytics:** Current vs. comparison period metrics (MoM & YoY), revenue trends, and multi-currency breakdown.
    * **Product Analytics:** Closed-won revenue, growth %, revenue share, and automated performance labels (`Top Performing`, `Growing`, `Stable`, `Declining`, `Underperforming`). *(Gracefully degrades if `Product Service Catalogue` is not installed.)*
    * **Employee Analytics:** Revenue leaderboard, won/lost deals, lead assignments & conversions, calls, and meetings with responsive mobile cards.
    * **Call Analytics:** Total/inbound/outbound volume, Held/Not Held/Not Received rates, average duration, daily/weekly/monthly trends, and linked lead/opportunity outcomes.
  * **Global Filter Bar & Exports:** Date presets (`Today`, `Yesterday`, `Last 7/30/90 Days`, `This/Last Month`, `Quarter`, `Year`, `Custom`), MoM/YoY comparison toggle, Employee, Team, Product, Currency filters, and ACL-enforced CSV export.
  * **Self-Contained Visuals & Security:** Zero external CDN dependencies (native SVG line, bar, and donut charts with dark-mode support) and full EspoCRM role/team/record-level ACL enforcement across all 6 API endpoints.

---

## 🚦 Recommended Installation Order

If you are installing the **Enterprise Custom Suite Bundle**, install order does not matter because all core dependencies are bundled together (simply install `espocrm-performance-analytics-1.0.3.zip` afterward if you want the latest `1.0.3` analytics UI).

If you choose to install packages **individually**, follow this order to satisfy dependency requirements:

```mermaid
flowchart TD
    Step1["Step 1: espocrm-personalization-1.0.0.zip<br>(White-label branding)"] --> Step2["Step 2: espocrm-activity-monitor-1.0.0.zip<br>(KPI dashboard)"]
    Step2 --> Step3["Step 3: espocrm-product-service-1.0.0.zip<br>(Product catalog foundation)"]
    Step3 --> Step4["Step 4: espocrm-saas-subscriptions-1.0.0.zip<br>(Requires Product Service)"]
    Step4 --> Step5["Step 5: espocrm-web-push-notifications-1.0.0.zip<br>(Web push engine)"]
    Step5 --> Step6["Step 6: espocrm-sales-productivity-pack-1.0.0.zip<br>(Sales workflows & calendar)"]
    Step6 --> Step7["Step 7: espocrm-performance-analytics-1.0.3.zip<br>(Sales, product, employee & call analytics)"]
```

### Dependency Matrix

| Installation Step | Extension Package | Dependencies | Notes |
|:---:|:---|:---|:---|
| **Step 1** | `espocrm-personalization-1.0.0.zip` | *None* | Safe to install first; sets up branding and assets. |
| **Step 2** | `espocrm-activity-monitor-1.0.0.zip` | *None* | Adds oversight endpoints and dashboard layout. |
| **Step 3** | `espocrm-product-service-1.0.0.zip` | *None* | **Foundational.** Must be installed before SaaS Subscriptions. |
| **Step 4** | `espocrm-saas-subscriptions-1.0.0.zip` | **Product Service** | Links directly to `CProductService` entities. |
| **Step 5** | `espocrm-web-push-notifications-1.0.0.zip` | *None* | Requires PHP `curl` and `openssl`. |
| **Step 6** | `espocrm-sales-productivity-pack-1.0.0.zip` | *None* | Enhances Leads, Calls, and Meetings. |
| **Step 7** | `espocrm-performance-analytics-1.0.3.zip` | *Optional: Product Service* | Standalone; Product tab integrates with `CProductService` when present. |

---

## 💻 Installation Walkthrough

### Method 1: Via EspoCRM Web Administration UI (Recommended)

1. Log in to your EspoCRM instance as an **Administrator**.
2. Click the top-right hamburger menu (`≡`) or gear icon and select **Administration**.
3. Under the *Customization* section, select **Extensions** (or navigate directly to `/#Admin/extensions`).
4. Click **Choose File** (or *Browse*) and select your desired `.zip` package:
   * To install everything: choose `espocrm-enterprise-custom-suite-1.0.0.zip`, then optionally install `espocrm-performance-analytics-1.0.3.zip` to upgrade to `1.0.3`.
   * Or choose individual packages in the [Recommended Installation Order](#-recommended-installation-order).
5. Click **Install**.
6. The installer will copy files, register metadata, execute schema updates, and rebuild backend caches.
7. Perform a hard refresh on your browser (`Ctrl + F5` or `Cmd + Shift + R`) to load the updated frontend scripts.

---

### Method 2: Via EspoCRM CLI (Terminal)

For automated server deployments, SSH environments, or Docker containers:

```bash
# Navigate to your EspoCRM root directory
cd /var/www/html/espocrm

# Option A: Install the Enterprise Master Bundle (+ latest Performance Analytics 1.0.3)
php command.php extension --file="/path/to/espocrm-enterprise-custom-suite-1.0.0.zip"
php command.php extension --file="/path/to/espocrm-performance-analytics-1.0.3.zip"

# Option B: Install individual extensions in order
php command.php extension --file="/path/to/espocrm-personalization-1.0.0.zip"
php command.php extension --file="/path/to/espocrm-activity-monitor-1.0.0.zip"
php command.php extension --file="/path/to/espocrm-product-service-1.0.0.zip"
php command.php extension --file="/path/to/espocrm-saas-subscriptions-1.0.0.zip"
php command.php extension --file="/path/to/espocrm-web-push-notifications-1.0.0.zip"
php command.php extension --file="/path/to/espocrm-sales-productivity-pack-1.0.0.zip"
php command.php extension --file="/path/to/espocrm-performance-analytics-1.0.3.zip"

# Rebuild cache and apply schema updates
php command.php rebuild

# Verify installed extensions
php command.php extension --list
```

---

## ⚙️ Post-Installation Setup & Configuration

### 1. Web Push Notifications Configuration
1. In EspoCRM, go to **Administration > Settings** (or user preferences).
2. Click **Enable Desktop Push Notifications**.
3. When prompted by your web browser, click **Allow**.
4. Ensure your server cron job is running every minute to process meeting alerts:
   ```crontab
   * * * * * php /var/www/html/espocrm/cron.php > /dev/null 2>&1
   ```

### 2. Navigation Bar Tabs
If newly added entities (`Performance Analytics`, `Activity Monitor`, `Product Service`, `SaaS Subscriptions`) do not appear in the navbar:
1. Navigate to **Administration > User Interface**.
2. Drag the new entities from the **Available Tabs** column to the **Visible Tabs** column.
3. Click **Save**.

---

## 🔐 Package Cryptographic Integrity (SHA-256)

Always verify the integrity of your downloaded `.zip` packages before deploying to production environments:

```text
cbd1a8832c94dfb32a4dc5c91e3035857453d841beea64d484f76e75dc211714  espocrm-activity-monitor-1.0.0.zip
0a90e31375c5d13cdf6f698e0290d7f9a1e7768464bc945592d3ec1c38a80dfd  espocrm-enterprise-custom-suite-1.0.0.zip
324ab9bf4025329e7427a643da7bf26f06a3b175aa267f55565d2c4da47050fb  espocrm-performance-analytics-1.0.3.zip
05add2596893d38ea1226e1091e5b2aa6e2dc98dd39e1f62b5ed77cf74265409  espocrm-personalization-1.0.0.zip
b2463fd1c3b61a83b0c3860230ffbf391e6861334e524b143fa683f792291d3d  espocrm-product-service-1.0.0.zip
71e9c3c195b145ac6befb60e63a2b799b01a1089426c255cdc3486330774202a  espocrm-saas-subscriptions-1.0.0.zip
d1430391044ef435d15c21083bcbacc5de5b5bae22ccf64a293168cde59cc4e1  espocrm-sales-productivity-pack-1.0.0.zip
9a4c5f80f60560dd6ff822fa0088b57c524f37b3d49a1df772318fc7227d00fd  espocrm-web-push-notifications-1.0.0.zip
```

### Verification Commands:
* **Linux / macOS:**
  ```bash
  sha256sum -c checksums.sha256
  ```
* **Windows (PowerShell):**
  ```powershell
  Get-FileHash -Algorithm SHA256 *.zip
  ```

---

## 🔄 Uninstallation

To remove any extension cleanly:

* **Via Web UI:** Go to **Administration > Extensions**, find the extension row, click the dropdown menu (`v`), and click **Uninstall**.
* **Via CLI:**
  ```bash
  php command.php extension -u --name="Performance Analytics"
  php command.php rebuild
  ```

---

## 🛠️ Troubleshooting

| Issue | Cause | Resolution |
|---|---|---|
| **Upload fails with "File size exceeds limit"** | PHP `upload_max_filesize` is lower than package size. | Increase `upload_max_filesize = 10M` and `post_max_size = 10M` in `php.ini`. |
| **"Permission denied" during installation** | Web server does not have write access to `custom/` or `client/custom/`. | Run `chown -R www-data:www-data data/ custom/ client/` (or your web server user). |
| **Old branding, charts, or UI persists** | Browser cached previous static assets. | Press `Ctrl + Shift + R` (`Cmd + Shift + R` on Mac) to bypass cache. |
| **SaaS Subscriptions shows entity error** | Missing `CProductService` dependency. | Install `espocrm-product-service-1.0.0.zip` first, then run `php command.php rebuild`. |
| **Product Analytics tab shows empty state** | `Product Service Catalogue` not installed or opportunities not linked to products. | Install `espocrm-product-service-1.0.0.zip` and link products to Opportunities. |

---

## 📄 License & Maintainer

Maintained by **CGIT Engineering Team**.  
For enterprise support or feature inquiries, visit [CGIT GitHub Organization](https://github.com/MIHMahmudEli).
