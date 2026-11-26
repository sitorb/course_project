# Governance policies

1. Bronze raw data is immutable.
2. Nothing is deleted without a record (deduplication log and quarantine table).
3. Each layer is reconciled with the previous layer.
4. A change to cleaning rules requires downstream rebuilding and reconciliation.
5. Names use layer prefixes and snake_case in the Lakehouse.
6. Metric definitions are fixed and documented in the README.
7. Secrets are not stored in notebook code or version history. The OpenAQ key is supplied at runtime; a secret store such as Azure Key Vault is a planned improvement.
8. Access is controlled through workspace roles.
9. Provider licences and redistribution terms must be reviewed. This review is not yet documented for TLC, World Bank and ECB.
10. Bronze data is retained to support replay. Refresh is currently manual.

Not implemented (optional in the scope): Microsoft Purview lineage and row-level security.
