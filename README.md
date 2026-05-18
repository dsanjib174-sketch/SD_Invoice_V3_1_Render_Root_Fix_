# SD Invoice V3.1 Enterprise Stabilization

Fixed and added:
- 405 login issue fixed
- ROC customer-wise rate auto-fetch in invoice
- Zoho-style professional invoice print
- Terms & Conditions in invoice/CN/quotation/proforma
- Payment terms and due date support
- QR payment block
- Email and WhatsApp API configuration placeholders
- GST/GSP and Tally/SAP retained
- Audit/backup/export retained

Replace in GitHub:
- app.py
- requirements.txt

Render:
Build Command: pip install -r requirements.txt
Start Command: gunicorn app:app
