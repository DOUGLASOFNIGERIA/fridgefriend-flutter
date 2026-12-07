# FridgeFriend — Review & Next Steps

## What was refined (planned/implemented)
- Expiry-first sorting, use-soon/expired status, add/edit/delete/mark-used, local persistence.
- Dashboard counts for fresh / expiring soon / expired.

## Systematic review (remaining / recommended)

### Product & UX
- [ ] Push/local notifications for "expires tomorrow" (flutter_local_notifications).
- [ ] Barcode scan to add items quickly (mobile_scanner).
- [ ] "Use soon" recipe suggestions based on expiring items.
- [ ] Household sharing (multi-device sync) with optional account.
- [ ] Quantity units (pcs/g/ml) and consumed-partial flow.
- [ ] Accessibility/large-text pass.

### Data & reliability
- [ ] Move storage to sqflite for scale + migrations.
- [ ] Export/import inventory (CSV/JSON).
- [ ] Undo for delete/used actions (snackbar action).
- [ ] Date/timezone edge-case tests.

### Quality
- [ ] Widget tests for add/edit/sort/expiry states.
- [ ] Golden tests for key screens.
- [ ] Lint + CI (flutter analyze/test).

### Store readiness
- [ ] Real app icon/splash, app name localization.
- [ ] Privacy policy (local-only data).
- [ ] Play/App Store screenshots + listing.
- [ ] Android signing + iOS signing configs.
