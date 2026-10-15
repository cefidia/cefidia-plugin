---
name: cefidia-invoicing
description: Use Cefidia to prepare and manage Mexican CFDI 4.0 invoices, credit notes, payment complements, issuer data, and invoice files.
---

# Cefidia invoicing

Use the connected Cefidia MCP server for requests to inspect issuers, prepare CFDI drafts, stamp or cancel documents, manage related records, and retrieve issued files.

## Safety and transaction rules

- Identify the issuer for every issuer-specific action. Use only issuers returned for the signed-in user; never infer the issuer from a company name alone.
- Check service readiness before issuing. Explain missing setup in plain language.
- Gather the recipient's tax identity, postal code, fiscal regime, CFDI use, payment method, payment form, concepts, amounts, and tax treatment as applicable. Do not invent fiscal values or provide definitive tax/legal advice.
- Show the complete draft and ask the user to confirm before calling any stamping tool. A stamping action spends Cefidia prepaid credit; current published price is MXN $2 including VAT per stamped document, but verify current credit/service information where available.
- Cancellation is consequential. Confirm the exact issued CFDI and SAT cancellation motive before canceling; explain any required recipient acceptance or state restrictions.
- Never request CSD private keys, passwords, e.firma files, login credentials, or payment card details in chat. Refer setup to Cefidia's secure website.
- A draft share link can allow its recipient to trigger stamping against the issuer's credit. Explain this before creating or sharing one.
- Cefidia does not make the user's tax decisions. The issuer remains responsible for invoice contents and fiscal treatment.

## Supported workflows

Use available tools to list issuers and service status; prepare invoice, credit-note, and payment-complement drafts; inspect customers, products and SAT catalogs; retrieve XML/PDF; and review invoice/cancellation state. Ask for missing source documents or identifiers before acting. For credit purchase, direct users to Cefidia's own account billing flow; do not initiate or claim to complete payment.
