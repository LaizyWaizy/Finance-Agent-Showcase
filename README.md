# Finance Agent: a local-first finance dashboard built around "no"

Finance Agent (working name *Financial Autopilot Lab*) is a personal finance dashboard that runs on one
Windows PC. It keeps its records in an encrypted vault, uses passkeys for sign-in and approvals, and
gives its local AI model no authority at all. It has no bank connection and cannot move real money.

This is a case study, not a release. The source code is not published here.

| At a glance | |
|---|---|
| Status | **Conditional.** Fine for synthetic simulation. **Not yet cleared for real financial records.** Not built for real transactions |
| Platform | Windows 10, 64-bit, CPython 3.14, local browser |
| Storage | SQLite held only in memory; the whole database is saved as one AES-256-GCM encrypted file |
| Sign-in | WebAuthn passkeys, plus confirmation typed at the local terminal |
| AI | Optional local model (Ollama), text advice only |
| Tests | 391 functional and browser tests on the latest version, plus two security suites ([results](#test-evidence)) |
| Security review | Internal and AI-assisted only. **No independent certification** |

![Simulation dashboard with four invented accounts and a read-only overview](images/02-simulation-overview.png)

*Simulation mode. Every name and amount in every screenshot is invented.*

## What it does

- **Simulation mode**: pretend paychecks, a savings suggestion, and a simulated checking-to-savings
  transfer that must pass preset limits and a multi-step approval.
- **Read-only records mode**: accounts, balances, bills, holdings and bank CSV files entered by the owner.
  It shows budgets, month-over-month spending and net worth history. It has no transfer function.

A vault's mode is fixed when it is created and stored inside the encrypted data. It cannot be switched later.

![Read-only records mode with invented accounts](images/05-read-only-accounts.png)

![Month-over-month spending, net worth history and bills from invented data](images/08-monthly-insights.png)

## Architecture

```mermaid
flowchart TB
    subgraph PC["One Windows PC"]
        T["Local terminal<br/>unlock, pair, authorize"]
        B["Browser dashboard"]
        S["Loopback web server<br/>session, CSRF, Host and Origin checks"]
        E["Rules engine<br/>limits, approvals, ledger, audit journal"]
        M["In-memory SQLite"]
        V[("Encrypted vault file<br/>+ 3 encrypted backups")]
        R[("Protected registry record<br/>latest version and hash")]
        A["Advisory module"]
        L["Local AI model (optional)"]
    end
    T --> E
    B <--> S --> E <--> M
    M <-->|"AES-256-GCM"| V
    E <--> R
    E -->|"3 totals and 1 yes/no"| A <--> L
    A -->|"checked text only"| S
```

| Layer | Technology |
|---|---|
| Server and rules | Python standard library HTTP server and purpose-built modules |
| Interface | Plain HTML, CSS and JavaScript with a strict content security policy |
| Encryption | `cryptography` (AES-GCM, Argon2id, HKDF), Windows DPAPI through `pywin32` |
| Passkeys | `py_webauthn` on the server, the browser's native WebAuthn prompt |
| Passphrase strength | `zxcvbn` plus extra rules for repeated and context words |
| Local AI | Ollama at a fixed loopback address |
| Testing | `unittest`, Playwright with Chromium, a software authenticator, fault injection |

Money is stored as whole cents. Runtime packages are locked by hash, and installed files are compared
with a stored manifest at start-up. That detects drift; it does not prove a package is trustworthy.

## The encrypted vault

SQLite never writes a working file to disk. After each change the full database is serialized, encrypted
and written as a new version.

- A random 256-bit data key encrypts the vault. The key is wrapped using the owner's passphrase through
  **Argon2id** (64 MiB, 3 passes, 4 lanes), then wrapped again with **Windows DPAPI** for that user.
- Encryption and integrity use separate keys derived with HKDF. Each saved version gets a new random nonce.
- Files and registry entries carry access rules for the owner and the system account only.
- A separate registry record holds the expected version and hash, so swapping in an old vault file alone
  is detected.
- Portable backups use their own random key and a separate passphrase.

```mermaid
sequenceDiagram
    participant E as Engine
    participant F as Vault folder
    participant R as Registry record
    E->>E: Check current state, apply change in memory
    E->>F: Write and flush the new encrypted version as "pending"
    E->>F: Keep an encrypted copy of the previous version
    E->>R: Record the exact pending version and hash
    Note over E,R: This is the commit point
    E->>F: Replace active file with pending file
    E->>R: Mark as committed
```

If the program stops before the commit point, the previous version stays valid. If it stops after, the next
start finishes that exact version. If the evidence is missing or damaged, the vault refuses to open instead
of guessing.

## Passkeys and approvals

A stolen browser session should not be enough to approve anything. Simulated approvals therefore need
evidence from two places: the browser and the terminal.

```mermaid
sequenceDiagram
    actor O as Owner
    participant B as Browser
    participant S as Server
    participant T as Terminal
    O->>B: Request approval of one exact transfer
    B->>S: Challenge request
    S-->>B: Waiting for terminal, 60 seconds
    O->>T: Authorize this ID and type the amount
    T->>S: Single-use grant
    O->>B: Type the confirmation and finish
    B->>S: Passkey signature over a fresh challenge, if a passkey is enrolled
    S->>S: Recheck limits, expiry, session and proof
    Note over S: Execution is a separate step, simulated only
```

![Approval waiting for the terminal step](images/04-approval-console-step.png)

- Until the owner enrols a passkey, approval relies on the paired session and the terminal alone.
- For every passkey response, the server checks the challenge, exact origin, signature, user verification, credential and counter.
- Adding a key needs the terminal. Once a key exists, it also needs a fresh signature from an existing key.
- In records mode, deleting or rewriting existing records needs a strong sign-in within the last five minutes.
- Three recovery sets of eight single-use codes give 24 codes. Only keyed verifiers are stored, and each set
  is exported as its own encrypted file.
- Using a recovery code revokes every passkey and session, freezes activity and grants no financial authority.

![Enrolling a virtual test passkey](images/03-passkey-enrolment.png)

*This enrolment used Chromium's virtual authenticator and a throwaway vault. The identifiers shown expired
with that session.*

## Threat model

| Threat | Main control | Position |
|---|---|---|
| Malicious web page calling the local server | Loopback only, exact Host and Origin, CSRF token, no CORS, strict content policy | Held in testing |
| Stolen vault file or backup | Authenticated encryption, Argon2id, DPAPI on the active vault | Held in testing; depends on passphrase strength |
| Edited vault file | Authentication tag, hash and keyed integrity checks | Detected; the vault refuses to open |
| Old vault file swapped in | Separate registry record | Detected |
| Old vault file **and** matching registry record restored together | None | **Not detected** |
| Copied browser session | Short sessions, passkey, terminal step | Cannot approve; can still read data and make routine edits until it expires |
| Hostile text in a CSV, note or model reply | Data is never treated as instructions; inert rendering; schema checks | Held in testing |
| Someone holding the vault passphrase on this PC | None by design: the passphrase is the master key | Accepted risk |
| Malware running as the same Windows user | None | **Out of scope; defeats every control** |

### Keeping the AI out of the decision path

The model receives monthly income, monthly expenses, known bills and a yes/no freshness flag. It gets no
names, transactions or credentials. Its reply must match a small schema and is shown as untrusted text. It has
no tools and no route to the rules engine. If it is missing or replies badly, a fixed message is used.

## Challenges and fixes

| Problem found | What changed |
|---|---|
| Early versions trusted the database file, so an edited row could look like an approval | Keyed integrity checks, then full encryption |
| One bearer key could approve transfers | Per-transfer approval tied to the terminal, then to a passkey |
| Deleting the registry record allowed an empty vault to replace a real one | A lasting "already used" marker is written before the first commit |
| Slow connections could starve the dashboard | Connections making the least progress are dropped first, with bounded queues |
| A delayed response could refill the page after logout | Every response is tied to the session that requested it |
| `12,50` was imported as $1,250.00 | Commas are accepted only as complete US thousands groups; anything else is refused |
| `(-12.50)` became income because two minus signs cancelled out | One sign convention per amount; contradictions are refused |
| Late-evening purchases moved to the next day or month | One rule: the date as written is the transaction date |
| Unknown deposits counted as income | They stay "unreviewed" and out of totals until the owner decides |
| Logging out hid financial data but left it in the page | The page is restored to its original empty state on every lock |

![Import preview: a duplicate is recognised and an unknown deposit is left unreviewed](images/06-import-preview.png)

![An ambiguous amount is refused, not guessed](images/07-ambiguous-amount-refused.png)

*The preview above contains one row with the amount `12,50`. The app refuses the file.*

Many of the later problems were accuracy bugs, not break-ins. A finance tool that is secure and wrong is
still wrong.

## Test evidence

These are results recorded during development. The suites were not run again for this case study.

| Version | Where | Functional and browser | Adapted audit suite | Security suite |
|---|---|---|---|---|
| Release candidate `8f100cb` | **Real Windows** | 344 of 344 passed | 192 run: 190 passed, 1 skipped, 1 expected failure | 229 run: 222 passed, 2 skipped, 5 expected failures |
| First fixes `b011611` | **Real Windows** | 368 of 368 passed | 192 run: 190 passed, 1 skipped, 1 expected failure | Not run on Windows; emulated: 224 passed, 5 expected failures |
| Latest `e1b2c84` | Emulated Windows layer | 391 run: 386 passed, **5 failed** | 192 run: 191 passed, 1 expected failure | 229 run: 224 passed, 5 expected failures |

- **The latest version has no accepted Windows test run yet.** Its five failures are tests that need real
  Windows features, and the same five fail on the previous version in that environment.
- For the latest fixes, 25 of 27 new tests failed on the previous version and all 27 pass now. The other two
  guard behaviour that was already right. Three new browser tests went from 0 to 3 passing.
- An *expected failure* is a test for a known, unfixed weakness. The five are two forms of rollback, the
  passphrase acting as master key, one session being able to crowd out passkey requests, and looser simulation
  limits not needing a fresh passkey signature.
- An earlier Phase 4 build was rejected after a layout test failed on Windows at two screen widths. The layout was fixed and
  the next build passed.

## Release status

| Use | Decision |
|---|---|
| Synthetic simulation | **Go** |
| The owner's own records, read only | **No-go for now.** Becomes a conditional go when the conditions below are met |
| Bank connections or real transactions | **No-go.** Needs a different architecture |

The release candidate review gave a conditional go for read-only records. A later audit of the fixed version
found seven more accuracy and privacy problems and returned a no-go. Those seven are fixed in the latest
version, which must still:

1. pass the full suite on real Windows;
2. have the fixes checked by someone other than their author;
3. be tried with a physical passkey, and complete a backup and restore drill;
4. run on a PC with disk encryption enabled, with the remaining risks below accepted by the owner.

## Known limitations

- Restoring an old vault together with its matching registry record is not detected. This can bring back
  revoked passkeys and used recovery codes.
- Malware running as the same Windows user defeats the design.
- Unlocked data exists in memory and could reach the page file, hibernation file or a crash dump.
- Physical passkeys, phones and biometric prompts have not been tested, only virtual and software ones.
- DPAPI isolation from a second Windows account has not been tested.
- Bills have no "paid" state. A paid bill counts as due until it is removed or its date is changed.
- Budgets and net worth are arithmetic on what the owner entered. They are not financial, tax or investment
  advice.
- The page header still says "Simulation only" in records mode.

## AI-assisted development

This project was built with substantial help from two AI coding assistants, Anthropic's Claude and OpenAI's
Codex, directed by the author. Both wrote code, tests and documentation, and each reviewed work by the other.
Claude also prepared this case study.

That matters for the security claims:

- The release candidate review was done by the same assistant that wrote those phases, so it is a
  **self-review**.
- Reviews by the other assistant caught real defects, but they are not a professional or independent audit.
- **No independent security certification exists, and none is claimed.**

## About the screenshots

They come from the latest version, run unmodified in throwaway vaults filled with invented data. A test script
stood in for the owner at the terminal and used a virtual passkey. Images were cropped but not retouched.

## What is not here

Source code, real financial data, vault files, keys, passphrases, recovery codes, private databases and
internal logs.

## Rights

Copyright belongs to the author. All rights are reserved. You are welcome to read this case study; please ask
before reusing it. Product names belong to their owners and are used only to identify the technology. No
affiliation or endorsement is implied.
