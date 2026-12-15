# 0.1.0 (Dec 15, 2026)
* Migrated delegator from IAM user to IAM role.
  * Upgrading destroys the `delegator` IAM user and its access key.
  * The `delegator` output is now `{ role_arn, session_duration }`; it no longer has `access_key`/`secret_key`.
  * Requires `aws-subdomain` 0.8.2 or later on every connected subdomain.
* Added `var.nullstone_delegators` to provide an explicit list of roles that can perform operations on this domain.
* Use `aws_tags` instead of `tags`.
