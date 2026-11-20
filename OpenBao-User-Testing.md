**Status:** Team walkthrough in progress. Participant testing pending.

## Test environment

OpenBao 2.7.1, running locally in dev mode with three mock secrets.
The walkthrough uses a restricted employee account.

## T1 — Find and copy a development database password

**Task:** Find and copy `DB_PASSWORD` for Project A's development environment.

**Observation:** On the Secrets Engines page, I wasn't sure where to start.
I received a hint to click `secret/`.

**Navigation:** `secret/` → `projectA/` → `dev/` → `db`

**Outcome:** Completed with one navigation hint. The mock value was masked by default. I copied it and verified the pasted value locally.

**Timing:** Not recorded.

<img width="1919" height="1043" alt="屏幕截图 2026-11-20 112147" src="https://github.com/user-attachments/assets/1f40651a-b08a-4b10-9970-73c6f9905f44" />
<img width="1919" height="1042" alt="屏幕截图 2026-11-20 112218" src="https://github.com/user-attachments/assets/0601fac9-8166-4c06-a3e9-28b9eaccaef6" />
<img width="1919" height="1043" alt="屏幕截图 2026-11-20 113236" src="https://github.com/user-attachments/assets/8af3ac31-028b-4b7e-b2e3-747772238485" />
