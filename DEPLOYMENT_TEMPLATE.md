# Deployment Template
Record actual OS, repo/ref, install path, runtime, port, database target and service name if needed.
1. Check prerequisites, free port and target DB identity; isolate test credentials from production.
2. Clone or update existing repo without discarding local config; install locked dependencies and build as required.
3. Configure environment securely; preserve existing secrets and certificates.
4. Run manually first, capture logs and test core workflow. Do not bypass safety guards.
5. Once stable, configure service/autostart and restricted firewall if required.
Update: stop affected service if needed → git pull --ff-only (on intended branch) → install/build if required → restart → verify. Keep known-good commit and backup/recovery plan. Never blindly reset local changes or migrate production DB.
Give one copy-paste command block per operation, tailored to the actual environment. Report errors and stop on failure.

## V1.1
Follow [Easy Deployment & Migration Standard](EASY_DEPLOYMENT_MIGRATION_STANDARD.md). For Windows Node.js default to independent HTTPS service with WinSW. Record runtime version, service account, port, certificate, config/backup paths. Supply Install.ps1, Update.ps1, Backup.ps1, Restore.ps1, Uninstall.ps1 as applicable. Stage updates before downtime, verify health and rollback; test restore and migration with isolated DB credentials. Stop old writer before cutover. Never overwrite production data automatically.

## V1.2 — Built-in System Update & Background Service
ใช้ [มาตรฐาน V1.2](SYSTEM_UPDATE_BACKGROUND_SERVICE_STANDARD.md) ตามความจำเป็นหลัง core workflow ผ่าน: WinSW background service, admin-only approved-release update UI, independent least-privilege updater, audit และ rollback. ไม่เปิด web update ก่อนทดสอบ security/recovery; ใช้ V1.1 manual update เป็น fallback.

## V1.3 — Easy Deployment Kit
Follow [Easy Deployment Kit V1.3](EASY_DEPLOYMENT_KIT_STANDARD.md): six BAT launchers with reviewed PowerShell, approved exact commit, verified backup, tested in-place update instead of mandatory folder swap, runtime and HTTPS health checks, app-only rollback. Web updater optional. Preserve DB target and safety flags; verify on actual Windows test environment before production.
