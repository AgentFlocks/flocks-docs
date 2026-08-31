# Flocks Pro

Flocks Pro is the Pro upgrade and license management module for Flocks. It is used to complete cloud account login, upgrade applications, approval status tracking, Pro component installation, License synchronization, and authorization status viewing locally.

## 1. Purpose

The Flocks Pro page answers the question "**How do I upgrade from the OSS edition and manage Pro authorization?**"

It mainly includes:

- Cloud account login.
- Submit a Flocks Pro upgrade application.
- View application status and historical applications.
- Download and install the Pro bundle.
- View License status, License ID, expiration time, remaining days, and quotas.
- Synchronize authorization information.
- View machine fingerprint and installation ID.

## 2. Feature Differences Between Pro and OSS

Flocks OSS is suitable for single-user, local, and community scenarios. Flocks Pro targets team collaboration, enterprise governance, and authorization management. The key differences are:

| Capability | OSS Edition | Pro Edition |
| --- | --- | --- |
| Account system | Single local `admin` account. | Multi-account system with `admin` / `member` roles. |
| User data isolation | One account uses shared sessions and Workspace. | Each user has their own session history and private Workspace directory. |
| Account management | Supports login, logout, and password change. | Supports user creation, role changes, password reset, user deletion, and quota management. |
| Audit logs | No audit log page. | Provides audit for account, authorization, and key system operations. |
| Authorization management | No License management. | Supports License status viewing, synchronization, expiration time, and quota management. |
| Upgrade management | Uses the OSS update process. | Supports Pro applications, approval status tracking, and Pro component installation. |

Note that Pro multi-account mainly isolates personal session history and personal Workspace directories. Platform capabilities such as Agent, Skills, Tools, devices, tasks, Workflow, models, and channels remain shared by the team by default, making centralized maintenance and reuse easier.

## 3. Cloud Account Login

Before upgrading, complete cloud account login. The page starts login locally, redirects to cloud login, and then redirects back for local confirmation.

Login statuses include:

- Not logged in.
- Logged in to a cloud account.
- Current session is missing cloud account information and requires login again.

After cloud account login is complete, you can submit an upgrade application.

## 4. Upgrade Application

### 4.1 Application Types

Upgrade applications can be:

- 30-day trial.
- POC authorization.
- Formal authorization.

The application form usually requires company and applicant name, and can also include email, phone, and application notes.

### 4.2 Application Status

Application statuses include:

| Status | Description |
| --- | --- |
| `pending` | Pending approval. |
| `reviewing` | Under review. |
| `approved` | Approved. Upgrade can start. |
| `activated` | Activated. |
| `rejected` | Rejected. |
| `cancelled` | Withdrawn. |
| `expired_unactivated` | Timed out before activation. |

If another application is already in progress, refresh its status or withdraw it before starting a new application.

## 5. Start Upgrade

After the application is approved, click Start Upgrade. The upgrade process downloads the Pro bundle and installs only the `flockspro` component. It does not upgrade OSS core.

Typical stages:

1. Download Pro bundle.
2. Backup.
3. Apply update.
4. Install Flocks Pro.
5. Build.
6. Restart service.
7. Complete.

After the upgrade installation, the page waits for the service to restart. If restart times out, refresh the page manually later to confirm the status.

## 6. License Management

### 6.1 View Authorization Status

After Pro is installed and activated, the page shows:

- Flocks Pro version.
- License status.
- License ID.
- License expiration time.
- Remaining days.
- Quotas, such as administrator count and member count.
- Authorization synchronization time.
- Installation ID and machine fingerprint.

### 6.2 Synchronize Authorization Information

Click synchronize authorization information to refresh License status. License operations are written to [Audit Logs](/en/md/modules/audit-logs).

### 6.3 License Status

Common License types include:

- Trial.
- Test authorization.
- Commercial authorization.

Common statuses include:

- Valid.
- Revoked.
- Expired.
- Replaced.

When the License becomes invalid, submit a new Flocks Pro application.

## 7. Pro Features

After Flocks Pro is enabled, more enterprise capabilities become available, typically including:

- [Account Management](/en/md/modules/accounts): multiple accounts, roles, quotas, and password reset.
- [Audit Logs](/en/md/modules/audit-logs): audit of administrator operations, authorization operations, and key events.
- User-private session history and private Workspace directories.
- License quota management.
- Pro component upgrades and synchronization.

Actual available capabilities depend on the current License and deployed version.

## 8. FAQ

### 8.1 Why can't I submit an upgrade application?

Common causes:

- Cloud account login is not complete.
- Another upgrade application is already in progress.
- Required fields are missing.
- Network or cloud approval interface is unavailable.

### 8.2 Does a Pro upgrade upgrade OSS core?

No. The current upgrade process downloads and installs the `flockspro` wheel from the Pro bundle. It does not upgrade OSS core.

### 8.3 Why are Pro features unavailable?

Check first:

- Whether Pro components finished installing.
- Whether the License is valid.
- Whether authorization has been synchronized.
- Whether the current user is an administrator.
- Whether the corresponding feature is limited by the License.

## 9. Related Modules

- [Account Management](/en/md/modules/accounts): Pro multi-account capability.
- [Audit Logs](/en/md/modules/audit-logs): Pro audit capability.
- [Model Inventory](/en/md/llm_models): after upgrade, Agent and Workflow still require an available model.
