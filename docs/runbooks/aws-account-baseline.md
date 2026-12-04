# Runbook: AWS account baseline

**Account:** LedgerPay (also the AWS Organizations management account) · **Region:** `ap-south-1` · **Owner:** account admin · **Introduced in:** P1-08

The one-time manual setup that makes the account safe before any Terraform runs against it. Most of it lives outside Git, so this page is its source of truth: change a setting, update this page. The account ID and SSO start URL are left out on purpose; they aren't secrets, but there's no reason to publish them.

**Target state:** root is locked away, humans get short-lived credentials through IAM Identity Center, and no long-lived access keys exist anywhere in the account.

## 1. Root user

Sign in as root only for the steps below and the few tasks that need root. Never for daily work.

| Setting | Value | Why |
|---|---|---|
| MFA | On (passkey or authenticator app; a second device as backup) | Root can do anything, including closing the account. A password alone isn't enough |
| Access keys | **None** | A root key can't be limited by any policy. If one leaks, it's game over |
| IAM user and role access to Billing information | **Activated** (Account settings) | Without it, SSO admins can't see Billing or Budgets, and P1-09 creates Budgets |

## 2. IAM Identity Center (human access)

| Setting | Value | Why |
|---|---|---|
| Instance type | **Organization instance**, home region `ap-south-1` | Only an organization instance supports permission sets and account assignments. An account instance is meant for single-app use |
| Identity source | Identity Center directory | Solo project. In a company this would be the corporate IdP (Okta, Entra ID) |
| MFA prompt | **Every time they sign in** | MFA protects the session that hands out credentials |
| User without a registered device | **Must register one at sign-in** | Stops a user signing in without MFA |
| Admin user | One user, MFA device registered | Daily admin identity |
| Permission set | `AdministratorAccess`, session 4–8 h | Broad, but short-lived and behind MFA. Least privilege is applied to machine roles (CI, pods) from P1-09 on |
| Assignment | Admin user → `AdministratorAccess` → this account | |

## 3. IAM users and access keys

| Rule | Why |
|---|---|
| **No IAM user has an access key** | Long-lived keys are the most common way AWS accounts get breached. Humans use SSO; CI uses GitHub OIDC (P1-09); pods use EKS Pod Identity (Phase 2) |
| No new IAM users for people | Identity Center is the only way humans sign in |

An IAM user from the account's early days (`Abhoy2`, in the `Admin` group, with a console password) still exists. Its only access key, never used, was deleted in P1-08. Deleting the user entirely is recommended: root + MFA is the break-glass path, SSO is the daily path, and a third admin path is only more to secure.

## 4. CLI access

`~/.aws/config` (no `~/.aws/credentials` entry for this account):

```ini
[profile abhoy-devops]
sso_session = abhoy-devops
sso_account_id = <account-id>
sso_role_name = AdministratorAccess
region = ap-south-1
output = json

[sso-session abhoy-devops]
sso_start_url = <identity-center-start-url>
sso_region = ap-south-1
sso_registration_scopes = sso:account:access
```

Created with `aws configure sso`. Daily use:

```bash
aws sso login --profile abhoy-devops
export AWS_PROFILE=abhoy-devops
```

## 5. Verify the baseline

Run after any change to the account, and before P1-09.

```bash
export AWS_PROFILE=abhoy-devops

# 1. Credentials come from SSO: expect assumed-role/AWSReservedSSO_AdministratorAccess_.../<user>
aws sts get-caller-identity

# 2. Root: expect RootMFA = 1, RootKeys = 0
aws iam get-account-summary \
  --query 'SummaryMap.{RootMFA:AccountMFAEnabled,RootKeys:AccountAccessKeysPresent}'

# 3. IAM user access keys: expect no key lines
for u in $(aws iam list-users --query 'Users[].UserName' --output text); do
  echo "user: $u"
  aws iam list-access-keys --user-name "$u" \
    --query 'AccessKeyMetadata[].[UserName,AccessKeyId,Status]' --output text
done

# 4. Identity Center is an organization instance owned by this account
aws sso-admin list-instances --query 'Instances[].[OwnerAccountId,Status]' --output text
aws organizations describe-organization --query 'Organization.MasterAccountId' --output text
```

## 6. If a long-lived key is found

1. Check whether it's in use: `aws iam get-access-key-last-used --access-key-id <id>` (`N/A` means never used).
2. If it's used, move the caller to SSO, OIDC or Pod Identity first.
3. Deactivate it, wait a day if it was in use, then delete it:
   ```bash
   aws iam update-access-key --user-name <user> --access-key-id <id> --status Inactive
   aws iam delete-access-key --user-name <user> --access-key-id <id>
   ```
4. Re-run section 5. In the console, check the account ID in the top-right before deleting anything.
