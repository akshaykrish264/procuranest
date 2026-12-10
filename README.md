# ProcuraNest

Supplier portal with sealed bidding for ERPNext v16. Desk (`/desk`) styling is not touched.

## What it does
- **Supplier portal** at `/supplier` (React, built with Doppio from `supplier/`): open RFQs, quotation entry, quotations, purchase orders, invoices, account.
- **Sealed bidding** on Request for Quotation: Bid Start, Bid End and Bid Opening (read only once the RFQ is submitted). Procurement users see supplier quotations only after Bid Opening.
- **Quotation entry**: quantities are fixed to the RFQ; the supplier enters rates only and can change a draft until Bid End. No buyer price list or pricing rules on supplier quotations.
- **Item tax**: an item with an Item Tax Template shows a Tax column and tax totals; with no template, no tax is shown.
- **Portal users**: a User flagged "Portal User" reaches only the portal and the `procuranest.portal_api` methods.
- **Jinja portal styling**: `public/css/portal.css` plus template overrides for the stock portal list and detail pages.

## Custom fields (fixtures)
`procuranest/fixtures/custom_field.json`, module "ProcuraNest":
- Request for Quotation: Bidding Schedule section, `custom_bid_start`, `custom_bid_end`, `custom_bid_opening` (+ 2 column breaks)
- User: `custom_portal_user`, `custom_portal_supplier`

## Install (when it is time)
```bash
cd ~/oerp-v16-bench
bench pip install -e apps/procuranest
echo "procuranest" >> sites/apps.txt
(cd apps/procuranest/supplier && yarn install && yarn build)
bench --site <your-site> install-app procuranest
bench --site <your-site> clear-cache
bench --site <your-site> clear-website-cache
```
Do not install it on a site that also has `oerp_portal`: both use the same routes (`/supplier`, `/rfq` redirects), hooks and custom fields.

## Template overrides
| File | Overrides | Affects |
|---|---|---|
| `public/css/portal.css` | - | portal pages only |
| `templates/includes/transaction_row.html` | erpnext same path | rows of all transaction lists |
| `templates/includes/list/list.html` | frappe same path | adds header row only when the list uses `transaction_row.html` |
| `templates/pages/order.html` + `order.py` | erpnext same path | every transaction detail page |

These are copies of ERPNext/Frappe templates (version-16 branch, Dec 2026). After a major ERPNext upgrade, diff them against the originals.

## Branding
- Logo: `public/images/procuranest-logo.svg`; mark / favicon: `public/images/procuranest-mark.svg`
- Colours: brand deep teal `#0F5F66`, dark `#0B4A50`, soft `#E4F2F1`, link `#0B7285`, accent amber `#F2A93B`

## Rollback
```bash
bench --site <your-site> uninstall-app procuranest
```
