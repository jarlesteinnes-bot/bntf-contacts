# BNTF Contacts

This repository manages the contact information for Bristow Norge Teknisk Forening (BNTF) board members. The data is used by the BNTF mobile app and can be edited using the companion macOS app.

## Structure

- `contacts.json`: Contains the current contact information for all board members
- `.github/workflows/validate.yml`: GitHub Action to validate contact data format
- `schema.json`: JSON Schema defining the contact data format

## Data Format

The contact list is stored in `contacts.json` with the following structure:

```json
{
  "last_updated": "ISO 8601 timestamp",
  "contacts": [
    {
      "id": "unique identifier",
      "name": "Contact name",
      "position": "Board position",
      "email": "Contact email",
      "phone": "Optional phone number",
      "sortOrder": "Display order (0-based)"
    }
  ]
}
```

## Validation

All changes to `contacts.json` are automatically validated using JSON Schema validation through GitHub Actions. This ensures that the data format remains consistent and valid.