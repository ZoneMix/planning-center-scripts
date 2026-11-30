# Planning Center Scripts

Standalone Python and Node.js utility scripts for automating Planning Center Online (PCO) administration tasks.

> **Note:** For newer, structured CLI workflows with unit tests and confirmation prompts, see [pco_workflows](https://github.com/ZoneMix/pco_workflows).

## Included Scripts

### Python (`Python/`)

- `clean_authorized_pickups.py`: Parses and normalizes "Authorized Pickups" custom field values.
- `create_import_csv.py`: Converts raw spreadsheets into PCO-compatible import CSVs.
- `create_publishing_episode.py`: Creates a new episode in PCO Publishing.
- `get_field_definition_data.py`: Lists and inspects custom field definitions and values.
- `delete_birthdays.py`: Clears birthday values in bulk.
- `delete_field_example.py`: Deletes values for a specific custom field.
- `delete_all.py`: Bulk deletion script (**destructive**; test only in a sandbox account).

### Node.js (`NodeJS/`)

- `trusted_people/`: Node.js helper for managing trusted pickup people records.

## Setup and Safety

1. Provide PCO API credentials through environment variables (never commit `.env` files or API keys).
2. Always back up PCO data and test against a sandbox account before running any `delete_*` script.

## Documentation

- Human guides: [docs/README.md](docs/README.md)
- AI coding agents: [AGENTS.md](AGENTS.md) and [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md)
