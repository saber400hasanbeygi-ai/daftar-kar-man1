# DECO ART — Unified Android App

## Product direction
Build one Persian, RTL, offline-first Android app named **DECO ART** for wallpaper installation work. The visual system is premium black leather / charcoal with polished gold accents, compact controls, readable Persian typography, and a dedicated app icon showing wallpaper rolls, a measuring tape, and a wallpaper scraper (لیسه).

## Modules in the single app
1. **Dashboard** — upcoming bookings, active jobs, account balances, and monthly totals.
2. **Measurement & materials** — wall lengths, wall height, wallpaper roll calculation, underlayment area, wood glue and powder glue quantities, per-project wallpaper price, and saved estimates.
3. **Jobs / projects** — customer, coworker, address, roll count, manual per-roll installation price, underlayment area and price, appointment date, work date, delivery date, notes, editing and deletion.
4. **Jalali appointment calendar** — one booking per day, free/booked day indicators, Persian date and weekday, coworker selection from saved coworkers or free-text entry, edit/cancel booking, and a 9:00 AM reminder on the booked day showing the coworker name. Friday availability follows the user's chosen schedule.
5. **Accounting** — installation labor belongs to the coworker account; underlayment belongs to the customer account; payments, balances, ledger, and month-end reports.
6. **People & rankings** — shared coworker list, customer records, editable/removable coworkers where no linked records prevent deletion, and coworker ranking by job count and rolls.
7. **Backup / restore** — export and restore local data.

## Confirmed calculation rules
- Roll divisor: total wall length ÷ 1.55 when wall height is greater than 2 m; total wall length ÷ 2 when height is 2 m or less.
- Purchase roll count rounds up to a whole roll.
- Wood glue: 0.25 kg per purchased roll.
- Powder glue: one 250 g pack per 20 rolls, rounded up.
- Underlayment area = total wall length × wall height.
- Glue quantities are informational only, not added to project cost.
- Wallpaper roll price is entered manually per project and includes installation labor.
- Underlayment price is read from the selected saved setting (oil putty or drywall putty).

## Existing local data — preserve and migrate, never overwrite blindly
- Job/accounting store: `daftarKarMan_v2`
- Measurement projects: `dm_projects`
- Measurement price settings: `dm_settings`
- Appointment bookings: `nobat_bookings`
- Appointment coworkers: `nobat_coworkers`

The new app must read and retain these stores, merge coworker names without duplicates, and provide a backup before any migration. Do not silently delete old keys or replace existing user data.

## Android delivery
- Android only, intended for the user's Samsung phone.
- All normal app data remains on-device; no account or cloud service is required.
- Provide a directly installable APK, not only a source ZIP.
- Keep the existing source branches intact; all unified work is isolated on `deco-art-unified`.
- Test calendar month navigation, Persian date selection, all buttons, data persistence after app restart, and APK installation before calling a build complete.

## Important implementation notes
- The existing office app uses localStorage key `daftarKarMan_v2`.
- The measurement app uses `dm_projects` and `dm_settings`.
- The appointment app uses `nobat_bookings` and `nobat_coworkers`.
- The unified calendar must be integrated with jobs so a booking can be converted into a job without retyping the date or coworker.
- Do not claim 9:00 AM alarms work in the background until the Android alarm/notification implementation has been built and tested on-device.
