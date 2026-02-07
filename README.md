Capabilities
Detection + Root Cause (local/offline)
Local/offline AI-style RCA (no internet, no paid APIs)
Flags suspicious activity such as:
privilege escalation / new admins
new persistence (scheduled tasks/autoruns/cron/systemd)
suspicious new listeners/ports/services
firewall/policy changes
service tampering (stopped/disabled critical services)
Produces:
What was flagged (signals/evidence)
Root-cause hypothesis chain
Recommended course of action:
containment
evidence collection
eradication
recovery
hardening
Defense Operations
“Screenshot/capture” of system state (logs/configs/users/services/ports/etc.)
Baselines:
network baseline
persistence baseline
One-shot monitoring run
Windows firewall policy:
backup/export
restore/import
Incident export to a zip file (evidence bundle

Windows (PowerShell — Run as Administrator)
Unzip Guardian_Blue.zip to a folder, e.g.:
C:\Tools\GuardianBlue

Install (builds/publishes and sets up base directory):
type
cd C:\Tools\GuardianBlue
powershell -ExecutionPolicy Bypass -File .\deploy\install-windows.ps1

Run common actions:
.\deploy\gb.ps1 status
.\deploy\gb.ps1 startup-check
.\deploy\gb.ps1 snapshot
.\deploy\gb.ps1 baseline-network
.\deploy\gb.ps1 baseline-persist
.\deploy\gb.ps1 monitor-once

Launch the UI (shows AI flags + recommended actions):
powershell -ExecutionPolicy Bypass -File .\deploy\ui.ps1

If networking breaks (Windows):
.\deploy\gb.ps1 restore
.\deploy\gb.ps1 cleanup

Linux use:

Unzip to a folder, e.g.:
/opt/guardianblue

Install:
cd /opt/guardianblue
sudo bash ./deploy/install-linux.sh

Run common actions:
./deploy/gb.sh status
./deploy/gb.sh startup-check
./deploy/gb.sh snapshot
./deploy/gb.sh baseline-network
./deploy/gb.sh baseline-persist
./deploy/gb.sh monitor-once

UI is Windows-only (WinForms). Linux still generates AI cases and recommendations in logs/DB.

Commands (Guardian Blue CLI)
Run via wrappers:
Windows: .\deploy\gb.ps1 <command>
Linux: ./deploy/gb.sh <command>

Core
status — basic status
security-status — security posture summary
startup-check — verifies setup / expected paths
health — health diagnostics
snapshot — capture system/network/security state (“evidence snapshot”)
monitor-once — one monitoring pass
baseline-network — write/update network baseline
baseline-persist — write/update persistence baseline
incident-export <idOr#> [outZipPath] — export evidence bundle
Windows firewall safety
backup — export firewall policy (+ a few policy toggles)
restore — restore firewall policy (+ policy toggles)
Rules visibility (introspection)
rules-list — list available rulesets
rules-active — show currently active rules
rules-verify — verify rules integrity

Cleanup
cleanup [purge] — stop/remove Guardian artifacts it created where possible
(safe alternative to rollback/uninstall; those are disabled here)
