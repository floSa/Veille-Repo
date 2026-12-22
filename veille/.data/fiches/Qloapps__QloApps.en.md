# Qloapps/QloApps

> Hotel **booking system** and e-commerce site, for independent hotels or chains.

## The problem
A hotel wants to sell its rooms directly and manage bookings in the same place.

## What it actually does
A PrestaShop-type PHP application: public site, booking, payment, back office for rooms and rates.
A module dedicated to hotel inventory, extensible through modules.
API and iCalendar export.

## How it is wired
```mermaid
flowchart TD
  IDX["index.php"] --> DIS["Dispatcher.php"]
  DIS --> FC["FrontController.php"]
  FC --> MOD["hotelreservationsystem"]
  MOD --> CO["CheckoutProcess.php"]
  MOD --> OM["ObjectModel.php"]
  WS["webservice/dispatcher.php"] --> MOD
```

## Trying it
```bash
docker pull webkul/qloapps_docker
```

## Cost and gotchas
PHP 8.1 to 8.4 and MySQL 5.7 to 8.4, several PHP extensions; SSL certificate for payments. OSL-3.0 license.

## What it is not
Not a turnkey hosted service.
The demo credentials are not to be reused.

## Alternatives
None named in the README.

## For you
Skip: hotel business software in PHP, outside a data profile.
