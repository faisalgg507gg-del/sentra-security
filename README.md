SENTRA Security
اقرأ بالعربية
SENTRA is a local-first web configuration review and training toolkit for site owners, developers and students. 0.4.0 is a development snapshot. The CLI and loopback dashboard share a Python engine. No account, telemetry, external reputation lookup or hosted service is needed.
Mode
Scope
Public
One HTTP(S) GET. Review DNS resolution, TLS, response headers, limited HTML and separate link signals.
Verified
Recheck a domain proof, enforce a single-use permission and review exact HTTPS test paths.
Lab
Compare synthetic controls in a separate unprivileged Linux process with network syscalls blocked.
Audit
Read selected project files on supported POSIX systems. Review possible issues manually.
Demo
Show an offline synthetic report with a DEMO label.
Arabic dashboard with destination preview in version 0.4.0
DNS verification screen · Public report using a local fixture · Verified report using a local fixture · Linux training results
Installation
Use Python 3.11 or later. Enter the extracted source folder or a populated checkout of sentra-security. On macOS and Linux run:
python3 -m venv .venv
.venv/bin/python -m pip install .
.venv/bin/python -m sentra doctor
. .venv/bin/activate
On Windows use PowerShell or cmd:
py -m venv .venv
.venv\Scripts\python.exe -m pip install .
.venv\Scripts\python.exe -m sentra doctor
Use the environment's executable directly or activate with .venv\Scripts\Activate.ps1 in PowerShell or .venv\Scripts\activate.bat in cmd. POSIX descriptor checks gate local audit. The lab needs an unprivileged Linux account and libseccomp.so.2. See platform evidence.
First review
sentra --help
sentra demo --lang ar
sentra dashboard --lang ar
sentra scan public https://example.com --lang ar --format json
sentra scan https://example.com --redacted --format html --output sentra-report.html
sentra audit local ./my-project --fail-on-findings
sentra lab doctor
sentra lab run --save
Open the loopback URL printed by the dashboard. Use only appropriate, permitted targets. The example URL illustrates syntax. Public requests reject queries, fragments, userinfo and non-default ports. Redirects, embedded resources and scripts are never followed or run. The review covers the response sample only. Independently verify the domain before submitting payment or credentials.
Verified staging reviews
Obtain separate permission for the test environment, paths and checks. Shared identity, payment and hosting services require their own permission. Publish the exact TXT value returned by the first command. If you prefer an HTTPS file, use --method file with the exact bytes as text/plain and no trailing newline.
sentra verify start example.com --method dns
sentra verify check example.com
sentra scope create example.com --path /test --path /policy --check headers --check cache --cache no-store --acknowledge
sentra scope show SCOPE_ID
sentra scan verified --scope SCOPE_ID --confirm --format json
Keep the proof published until the review ends. Its 30-minute expiry caps the permission lifetime. The verified plan is single-use. Cancel via Ctrl+C or the dashboard. Revoke with sentra scope revoke SCOPE_ID or sentra verify revoke example.com. Remove the published proof afterwards. Contract details and limits
Local reports
Add --save to record a report under ~/.sentra/reports. The UUID goes to stderr. Use sentra report show ID, sentra report export ID --redacted --format html --output report.html, sentra report compare OLD_ID NEW_ID and sentra report delete ID --confirm. Export refuses existing paths. Saving and redacted export are independent. Review the output before sharing.
Exit codes are 0 for completed commands, 1 for failure, 2 for CLI usage, 3 for policy rejection, 4 for partial results, 5 for local findings with the optional CI flag and 130 for interruption.
Run offline tests with python -m unittest discover -s tests -v. Read the threat model, privacy policy, report format, distribution verification, contribution guide, security policy, MIT license and roadm
