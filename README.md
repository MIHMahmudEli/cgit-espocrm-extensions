# EspoCRM extension packages

This directory contains installable extensions for the customized EspoCRM system. Install individual packages through **Administration → Extensions**. The latest standalone Performance Analytics package in this directory is **1.0.3**.

## Available packages

| Extension | Package | Purpose |
| --- | --- | --- |
| Performance Analytics | [`espocrm-performance-analytics-1.0.3.zip`](espocrm-performance-analytics-1.0.3.zip) | Sales, product, employee and call reporting with filters, charts and CSV exports. |
| Activity Monitor | `espocrm-activity-monitor-1.0.0.zip` | Administrative activity dashboard and user activity summaries. |
| Product Service Catalogue | `espocrm-product-service-1.0.0.zip` | Product and service catalogue with pricing and CRM links. |
| SaaS Subscriptions & Plans | `espocrm-saas-subscriptions-1.0.0.zip` | Subscription plans, customer subscriptions and price history; requires Product Service Catalogue. |
| Web Push & Desktop Alerts | `espocrm-web-push-notifications-1.0.0.zip` | Browser notifications and scheduled meeting alerts. |
| Sales Productivity Pack | `espocrm-sales-productivity-pack-1.0.0.zip` | Lead lookup, activity defaults and calendar improvements. |
| Personalization & Branding | `espocrm-personalization-1.0.0.zip` | Branding and appearance changes. |
| Enterprise Custom Suite | `espocrm-enterprise-custom-suite-1.0.0.zip` | Bundle of the earlier extension releases. |

Performance Analytics versions 1.0.0, 1.0.1 and 1.0.2 are also retained in this directory. The 1.0.0 bundle has not been rebuilt with the 1.0.3 analytics interface; use the standalone 1.0.3 package for the latest changes.

## Detailed extension breakdown

### 1. Performance Analytics

**Package:** `espocrm-performance-analytics-1.0.3.zip`  
**Dashboard:** `/#PerformanceAnalytics`

This extension brings sales, employee, product and call metrics into one dashboard. It reads existing CRM records, including opportunities, leads, calls and meetings.

- **Executive Overview:** realized and weighted sales, won deals, lead and call summaries, revenue trends and leading products.
- **Sales Analytics:** current and comparison period metrics, revenue trends and a currency breakdown.
- **Product Analytics:** closed-won revenue by product, comparison-period growth, revenue share and a performance label. Product reporting needs the Product Service Catalogue integration and linked opportunities; other sections can be used without it.
- **Employee Analytics:** revenue rankings, won and lost deals, lead metrics, calls and meetings by employee. On small screens, the leaderboard is displayed as labeled cards.
- **Call Analytics:** status and direction totals, duration, trends, employee activity and outcomes of linked leads and opportunities.
- **Controls:** date range, comparison, employee, team, product and currency filters, plus a CSV export for the selected section. Filter behavior varies by report, as described below.

See [How the key figures work](#how-the-key-figures-work), [Product performance labels](#product-performance-labels) and [Current calculation limitations](#current-calculation-limitations) before interpreting the figures.

### 2. Activity Monitor

**Package:** `espocrm-activity-monitor-1.0.0.zip`  
**Dashboard:** `/#ActivityMonitor`

Provides an administrative activity dashboard with KPI cards, an active-user leaderboard, an entity breakdown and an activity timeline. The timeline includes field-change indicators; the package also includes time-range controls and export functionality. Access depends on the user's permissions.

See the [Activity Monitor guide](../../docs/Activity-Monitor.md) for its workflow and configuration.

### 3. Product Service Catalogue

**Package:** `espocrm-product-service-1.0.0.zip`  
**Catalogue:** `/#CProductService`

Adds the `CProductService` catalogue for products, services and subscription offerings. The package contains catalogue metadata, pricing hooks, activity-stream isolation and product links used with leads, calls and meetings. It also includes opportunity amount calculation behavior. The catalogue supplies the product data used by Product Analytics when opportunities are linked to products.

### 4. SaaS Subscriptions & Plans

**Package:** `espocrm-saas-subscriptions-1.0.0.zip`  
**Requires:** Product Service Catalogue 1.0.0 or later

Adds monthly subscription plans and client subscription records. It supports storing the agreed price as a snapshot and recording plan changes over time. Install Product Service Catalogue first, then create the relevant products and plans before assigning subscriptions to customers.

See the [subscription plans guide](../../docs/Subscription-Plans.md) for the plan and customer workflow.

### 5. Web Push & Desktop Alerts

**Package:** `espocrm-web-push-notifications-1.0.0.zip`

Adds browser push subscriptions, notification delivery and reminder jobs. Its package contains a service-worker-based push manager, VAPID key generation command and notification hooks, as well as call, meeting and popup reminder jobs. Browser notification permission and a working CRM scheduler are relevant to the notification and reminder workflow.

### 6. Sales Productivity Pack

**Package:** `espocrm-sales-productivity-pack-1.0.0.zip`

Adds text-search customizations across leads, accounts, contacts, opportunities, calls and meetings. It also includes lead-to-task prefilling, assigned-user defaults, lead-source configuration and calendar week-view styling. The package manifest describes Asia/Dhaka and 12-hour time formatting; review those settings against the target instance's requirements.

### 7. Personalization & White-Label Branding

**Package:** `espocrm-personalization-1.0.0.zip`

Applies CGIT branding to the application title, logos, favicons, login screens, navigation and notification imagery. Install this package only when those branding assets are appropriate for the target CRM.

### 8. Enterprise Custom Suite

**Package:** `espocrm-enterprise-custom-suite-1.0.0.zip`

An all-in-one package containing the earlier custom suite components, including Activity Monitor, the catalogue, subscriptions, push notifications, sales productivity and branding. The archive also contains an earlier Performance Analytics implementation. It has not been rebuilt with the standalone 1.0.3 analytics interface; installing the bundle does not update the bundle archive itself.

## General installation and setup

1. In the target CRM, open **Administration → Extensions** as an administrator.
2. Upload the selected ZIP and install it. For SaaS Subscriptions & Plans, install Product Service Catalogue first.
3. Refresh the browser, check the extension and user permissions, and open the relevant dashboard or entity tab.
4. Configure any integration-specific requirements, such as the CRM scheduler and browser notification permission for push reminders.

The equivalent CLI pattern from the target CRM directory is:

```bash
php command.php extension --file="path/to/extension-package.zip"
php command.php extension --list
```

## Install or upgrade Performance Analytics

The package manifest specifies EspoCRM **8.0.0 or later and earlier than 11.0.0**, with **PHP 8.1 or later**. Product reporting also requires the Product Service Catalogue extension and the opportunity-to-product link.

1. Sign in to the target CRM as an administrator and open **Administration → Extensions**.
2. Upload `espocrm-performance-analytics-1.0.3.zip` and select **Install**. EspoCRM can upgrade an earlier installed version using a newer package of the same extension name.
3. Refresh the browser and open `/#PerformanceAnalytics`.
4. Check the extension version and the reports using records appropriate to the selected filters.

Alternatively, from the target EspoCRM installation directory, provide the path to the package available on that server:

```bash
php command.php extension --file="path/to/espocrm-performance-analytics-1.0.3.zip"
php command.php extension --list
```

Installing the standalone package in one CRM instance does not update other instances or the existing bundle file.

## Using Performance Analytics

The dashboard has five sections: **Executive Overview**, **Sales Analytics**, **Product Analytics**, **Employee Analytics** and **Call Analytics**. Select a date range and optional employee, team, product or currency filters; use **Refresh** to reload or **Export CSV** to download the current section's report. Overview exports the sales report.

Date comparison options are **Previous period**, an immediately preceding period of equal length, and **Same period last year**. Sales and product reports show comparisons; employee and call views show metrics for the selected period. Filter support varies by report: the product and currency filters apply to opportunity-based sales and product calculations, while call and employee calculations do not apply those filters.

Version 1.0.3 adds responsive employee and product tables, clearer report labels, line charts for trends, a call outcome breakdown, and horizontal comparisons for product and employee revenue. The trend charts fill missing daily or weekly buckets between the first and last recorded bucket with zero.

## How the key figures work

- **Realized sales:** sum of amounts for opportunities currently marked **Closed Won**, using their close dates.
- **Open pipeline value:** sum of amounts for opportunities not marked Closed Won or Closed Lost. The dashboard includes opportunities with an expected close date in the selected range and open opportunities with no close date.
- **Projected revenue (weighted):** sum of each included open opportunity's amount multiplied by its probability. An opportunity with no probability contributes zero.
- **Win rate:** won deals divided by won plus lost deals, multiplied by 100. Open deals are excluded; a period with no closed deals returns N/A.
- **Lead figures:** the sales report counts leads created and leads converted using their respective event dates. The employee report counts leads created in the period and checks their current status.
- **Call outcome rates:** held, not-held and not-received counts divided by total calls. The linked-lead and linked-opportunity figures describe the current outcome of records linked to calls; they do not prove that a call caused a conversion.

Opportunity revenue is converted using the configured currency rates. Check the relevant CRM records and filters when reconciling dashboard totals.

### Product performance labels

Labels are assigned in this order, based on closed-won product revenue in the selected and comparison periods:

1. **Top Performing:** highest current-period revenue, or at least 25% of total current-period product revenue with non-negative or unavailable growth.
2. **Declining:** negative revenue growth, if the product was not already classified as Top Performing.
3. **Underperforming:** less than 10% of revenue, when more than two products are shown and no earlier condition applied.
4. **Growing:** positive growth, if no earlier condition applied.
5. **Stable:** none of the earlier conditions applied.

The highest-revenue product is Top Performing even if its revenue has declined. Product **Type** is taken from its catalogue record and does not determine its performance label.

## Current calculation limitations

- **Date boundaries:** opportunity close dates are date-only fields, but the current implementation converts the selected local range to UTC before comparing its date portions. In time zones such as Asia/Dhaka, a single-day selection can include an adjacent date and comparison periods can overlap. Check underlying records before relying on sales, product or employee opportunity totals and growth.
- **Growth from zero:** when the previous value is zero and the current value is positive, the implementation reports +100%. A percentage change from zero is mathematically undefined.
- **Pipeline history:** open pipeline and weighted projections use current opportunity stages and amounts, not saved historical snapshots. The sales comparison table does not show growth for these values.
- **Currency and product filters:** they do not filter the employee leaderboard or call metrics. A filter can therefore affect sales and product figures while leaving those reports unchanged.

## Uninstall

In **Administration → Extensions**, choose the extension and select **Uninstall**. The equivalent CLI command for this extension is:

```bash
php command.php extension -u --name="Performance Analytics"
```

## Package integrity

`checksums.sha256` lists the original 1.0.0 packages; it has not been updated for the later standalone analytics packages. To calculate the checksum of the current package in PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\packages\dist\espocrm-performance-analytics-1.0.3.zip
```

The SHA-256 of the 1.0.3 file at the time of this update is `324AB9BF4025329E7427A643DA7BF26F06A3B175AA267F55565D2C4DA47050FB`.
