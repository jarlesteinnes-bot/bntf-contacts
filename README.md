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

## Security

### Branch Protection
The main branch is protected with the following rules:
- Requires pull request reviews before merging
- Requires status checks to pass before merging
- Requires signed commits
- Includes administrators in these restrictions

### Code Owners
The repository uses CODEOWNERS to ensure appropriate review:
- Contact information changes require both admin and board member review
- Schema and workflow changes require admin review

### Token Management
The BNTF app uses secure token storage:
- GitHub API tokens are stored in the system Keychain
- Production tokens have limited scope and repository access
- Tokens can be rotated using the admin interface

### Pull Request Process
1. Create a new branch for your changes
2. Make your changes and commit them
3. Fill out the pull request template completely
4. Request reviews from appropriate CODEOWNERS
5. Address any feedback
6. Merge once approved and all checks pass

### Security Reporting
If you discover any security issues, please report them to security@bntf.no instead of creating a public issue.
