Grocery Stock Management PWA prototype

Included: local browser storage, product list, opening stock, purchase/sale records, low stock and expiry reminders, basic daily reports, JSON export/import, PWA manifest and service worker.

Important limitations:
- This is a prototype and should be tested before real business use.
- Data is stored in this browser on this device. It does not sync to other devices and clearing browser data may erase it.
- Publish over HTTPS before testing installation/offline support.
- Barcode scanning is not implemented in this minimal rebuild; barcode values can be entered manually and searched.
- Expiry is stored per product, not per batch. Profit is an estimate and excludes overhead, tax, discounts and FIFO accounting.
- No login, OTP, SMS, Supabase or cloud backup.
