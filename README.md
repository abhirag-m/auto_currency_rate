# auto_currency_rate
Auto Currency Rate Update A custom Odoo module that automatically fetches and updates live currency exchange rates, with support for AED to USD conversion during sales and a manual refresh option from the Settings panel.

# Auto Currency Rate Update

A custom Odoo module that automatically fetches and updates live currency exchange rates, with support for AED to USD conversion during sales and a manual refresh option from the Settings panel.

## Features

- **Auto Currency Conversion** – When creating a Sale Order in AED, the module automatically calculates and applies the live AED to USD exchange rate
- **Live Rate Fetching** – Fetches real-time currency rates from an external exchange rate API
- **Manual Refresh from Settings** – A **Refresh Rates** button is available in the Settings panel to instantly update all currency rates to the latest values
- **Multi-Currency Support** – On refresh, all configured currencies are updated simultaneously, not just AED/USD
- **Seamless Integration** – Works within Odoo's existing multi-currency framework without breaking standard workflows

## Workflow

1. User creates a **Sale Order** with currency set to **AED**
2. Module automatically fetches the **live AED → USD exchange rate**
3. The rate is applied and amounts are calculated accordingly
4. From **Settings → Currency Rates**, user can click **Refresh**
5. On refresh → all currencies are updated to their **current live rates**
6. Updated rates are reflected across all future transactions immediately

## Module Structure

```
auto_currency_rate/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   └── res_currency.py       # Core logic for fetching & updating rates
├── views/
│   ├── res_config_settings_views.xml   # Refresh button in Settings
│   └── res_currency_views.xml          # Currency rate views
├── data/
│   └── currency_rate_cron.xml          # Scheduled auto-update (optional)
└── security/
    └── ir.model.access.csv
```

## Installation

1. Copy the `auto_currency_rate` folder into your Odoo `custom_addons` directory
2. Restart the Odoo server:
   ```bash
   sudo systemctl restart odoo
   # or
   python odoo-bin -c odoo.conf -u auto_currency_rate
   ```
3. Go to **Apps** → Search `Auto Currency Rate` → Click **Install**

## Configuration

1. Go to **Settings → Technical → Currencies**
2. Enable the currencies you want (AED, USD, etc.)
3. Click the **Refresh Rates** button to load the latest rates
4. Rates will now auto-apply on Sale Orders

## Requirements

- Odoo 16 or 17, 18
- Python 3.8+
- Internet access (for live rate API calls)
- `requests` Python library

## Tech Stack

- Python (models, API integration)
- XML (views, security, cron data)
- Odoo ORM
- External Currency Exchange API (e.g., exchangerate-api.com or fixer.io)

## GitHub Repo Description (Short)

> Odoo module that auto-fetches live AED to USD exchange rates during sales and provides a one-click refresh in Settings to update all currency rates in real time.
