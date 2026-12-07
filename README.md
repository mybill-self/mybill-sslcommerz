# SSLCOMMERZ for MyBill

Cards, mobile banking and internet banking in Bangladesh through SSLCOMMERZ v4, with IPN and API refunds.

This is the official SSLCOMMERZ payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- SSLCOMMERZ website: https://www.sslcommerz.com
- SSLCOMMERZ API documentation: https://developer.sslcommerz.com/doc/v4/

## What it does

- Refunds through the API
- Signed webhook notifications

## Supported currencies

BDT, USD, EUR, GBP, AUD, CAD, SGD, INR and MYR

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **SSLCOMMERZ** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the SSLCOMMERZ credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Store ID | text | Yes |
| Store Password | password | Yes |

- **Store Password** — The API store password, not your merchant panel login.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-sslcommerz/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
