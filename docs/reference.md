# SSLCOMMERZ integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `sslcommerz`
- Class: `Modules\PaymentGateways\Sslcommerz\SslcommerzGateway`
- Installed path: `modules/payment-gateways/sslcommerz/SslcommerzGateway.php`

## Features

- `refunds` — refunds through the API
- `webhooks` — signed webhook notifications

## Settings

- `store_id` (text), required — Store ID
- `store_password` (password), required — Store Password. The API store password, not your merchant panel login.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
