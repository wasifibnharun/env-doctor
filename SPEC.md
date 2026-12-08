# EnvDoctor — MVP Specification

**Version:** 1.0.0  
**Status:** Implementation specification  
**Product:** EnvDoctor  
**Platform:** Windows-first CLI  
**Language:** Plain JavaScript (ESM + JSDoc)  
**Minimum runtime:** Node.js 18.18.0  
**Build step:** None  
**External dependencies:** None  
**Operating mode:** Strictly read-only

---

# 1. Product Definition

## 1.1 Purpose

EnvDoctor is a command-line diagnostic tool that helps developers identify likely local setup problems in unfamiliar Node.js repositories.

Its primary use case is a developer who has cloned a repository but cannot get the project running.

Rather than executing installation or startup commands, EnvDoctor inspects a limited set of project files, compares declared requirements against observable facts, and produces an actionable report.

The tool must explain:

1. What was checked.
2. What was found.
3. Why the finding matters.
4. How confident the diagnosis is.
5. What the developer should check or change manually.

EnvDoctor must never imply that a project will run successfully merely because its static checks pass.

## 1.2 Target Users

- Students learning Node.js development.
- Developers contributing to unfamiliar open-source repositories.
- Junior developers onboarding to existing projects.
- Developers troubleshooting local environment mismatches.
- Maintainers helping contributors resolve common setup problems.

## 1.3 Primary Use Case

A developer clones a Node.js repository.

The README suggests:

```powershell
npm install
npm run dev
```

The developer encounters a setup problem.

Instead of randomly changing versions, deleting lockfiles, or reinstalling dependencies, they run:

```powershell
node src/cli.js scan . --script dev
```

EnvDoctor inspects the repository without modifying it and reports relevant setup inconsistencies.

## 1.4 MVP Scope

The MVP implements exactly five diagnostic rules:

| ID | Rule |
|---|---|
| ED001 | Project manifest validation |
| ED002 | Node.js engine compatibility |
| ED003 | Package-manager consistency |
| ED004 | Environment key coverage |
| ED005 | Requested npm script availability |

The MVP includes:

- A read-only filesystem abstraction.
- A deterministic rule engine.
- Human-readable terminal output.
- Machine-readable `--json` output.
- Automated tests and broken-project fixtures.
- Windows-first path handling.
- Clear severity and confidence classifications.
- Documentation explaining supported checks and limitations.

## 1.5 Explicit Non-Goals

The MVP must not include:

- Automatic fixes.
- Package installation.
- Project script execution.
- Network requests.
- AI APIs.
- Cloud services.
- Telemetry or analytics.
- Accounts or authentication.
- A web dashboard.
- A database.
- A graphical installer.
- Dependency vulnerability scanning.
- Static analysis of application source code.
- Support for non-Node.js repositories.
- Recursive monorepo or workspace discovery.
- Automatic detection or execution of version managers.
- Runtime inspection of external applications.
- Automatic modification of project configuration.
- Claims that passing static checks guarantees a working application.

---

# 2. Implementation Constraints

## 2.1 Language Recommendation

**Use plain JavaScript with ESM and JSDoc because it runs directly without compilation or a build step.**

## 2.2 Minimum Node.js Version

**Minimum runtime: Node.js 18.18.0.**

This version provides the capabilities required by the proposed implementation:

- ECMAScript modules.
- Standard-library filesystem APIs.
- `node:test`.
- `node:assert/strict`.
- `node --test`.
- Modern JavaScript syntax needed by the MVP.

EnvDoctor must not use APIs introduced after Node.js 18.18.0.

Node.js 18 is no longer security-supported. Compatibility with it is intended to help developers inspect older environments, not to recommend it for new development.

The README must recommend using a currently supported Node.js LTS release.

### Runtime limitation

EnvDoctor obtains its detected Node.js version from:

```js
process.version
```

This identifies the Node.js runtime currently executing EnvDoctor.

It does not discover:

- Every installed Node.js version.
- Versions installed through another version manager.
- A version configured for a different terminal.
- The runtime that a deployment environment will use.

Reports must explicitly identify the detected runtime as the **current EnvDoctor process runtime**.

## 2.3 JavaScript Requirements

- All application source files use `.js`.
- EnvDoctor's root `package.json` declares `"type": "module"`.
- Use ESM `import` and `export`.
- Use JSDoc for interface documentation.
- No transpilation.
- No bundling.
- No build command.
- No third-party runtime dependencies.
- No third-party testing dependencies.
- Use Node.js standard-library APIs only.

Example package manifest:

```json
{
  "name": "envdoctor",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "engines": {
    "node": ">=18.18.0"
  },
  "scripts": {
    "test": "node --test"
  }
}
```

The `test` script belongs to EnvDoctor itself. It must never be confused with scripts belonging to inspected repositories.

## 2.4 Platform

Windows is the primary platform.

Initial testing must cover:

- Windows-style absolute paths.
- Relative paths.
- Paths containing spaces.
- CRLF line endings.
- File and directory permission failures.
- Windows junctions and symbolic links.
- Paths outside the selected root.

The implementation should avoid unnecessary platform-specific assumptions, but Linux and macOS compatibility is not an MVP acceptance requirement.

---

# 3. Rule Engine Contract

## 3.1 Finding Structure

Every finding must contain:

| Field | Type | Purpose |
|---|---|---|
| `id` | String | Stable diagnostic rule identifier |
| `severity` | Enum | `error`, `warning`, or `unknown` |
| `confidence` | Enum | `high`, `medium`, or `low` |
| `title` | String | Short, understandable finding title |
| `evidence` | Object | Safe factual evidence supporting the finding |
| `sourceFile` | String | Relative path to the relevant source file |
| `suggestedAction` | String | Action the developer may take manually |

JSDoc contract:

```js
/**
 * @typedef {"error" | "warning" | "unknown"} Severity
 * @typedef {"high" | "medium" | "low"} Confidence
 */

/**
 * @typedef {Object} Finding
 * @property {string} id
 * @property {Severity} severity
 * @property {Confidence} confidence
 * @property {string} title
 * @property {Object} evidence
 * @property {string} sourceFile
 * @property {string} suggestedAction
 */

/**
 * @typedef {"pass" | "skip" | "finding"} CheckStatus
 */

/**
 * @typedef {Object} RuleResult
 * @property {string} id
 * @property {CheckStatus} status
 * @property {Finding[]} findings
 */

/**
 * @typedef {Object} DiagnosticRule
 * @property {string} id
 * @property {(context: Object) => Promise<RuleResult>} check
 */
```

## 3.2 Severity Definitions

### Error

Use `error` only when inspected evidence proves that the specific modeled requirement is invalid or unavailable.

Examples:

- `package.json` contains invalid JSON.
- The requested ordinary npm script is definitely absent.
- A documented startup fallback has neither its declared script nor its required fallback file.

Do not use `error` merely because a configuration looks unusual.

### Warning

Use `warning` for a confirmed inconsistency that may require attention but does not prove the project will fail.

Examples:

- The current Node.js runtime does not satisfy the declared engine requirement.
- The declared package manager disagrees with the observed lockfile family.
- A local `.env` file is missing despite the presence of a template.

### Unknown

Use `unknown` when the tool lacks sufficient evidence or does not support the required interpretation.

Examples:

- Unsupported SemVer syntax.
- An inaccessible configuration file.
- Ambiguous npm lifecycle behavior.
- A malformed declaration whose meaning cannot be established safely.

Unknown findings must not be silently converted to errors.

## 3.3 Confidence Definitions

### High

The conclusion follows directly from conclusive evidence and implemented, tested semantics.

### Medium

The observed inconsistency is clear, but it may not create a practical problem.

### Low

The evidence is incomplete, unsupported, or ambiguous.

Recommended defaults:

| Situation | Severity | Confidence |
|---|---|---|
| Invalid JSON manifest | Error | High |
| Supported engine-range mismatch | Warning | High |
| Conflicting package-manager indicators | Warning | Medium |
| Missing environment key names | Warning | Medium |
| Confirmed missing ordinary script | Error | High |
| Unsupported syntax | Unknown | Low |

## 3.4 Rule Outcomes

A rule may return:

- `pass`: the relevant check completed without a finding.
- `skip`: the check was inapplicable or blocked by an already reported prerequisite.
- `finding`: one or more findings were produced.

`pass` and `skip` are display statuses, not finding severities.

The JSON report contains findings only.

If ED001 establishes that the manifest is invalid, manifest-dependent rules must be skipped rather than producing duplicate speculative findings.

ED004 may still run independently if its required files can be inspected safely.

## 3.5 Rule Execution Order

Rules execute in this fixed order:

1. ED001
2. ED002
3. ED003
4. ED004
5. ED005

Findings must be returned in deterministic order.

The same project state, runtime input, and CLI arguments must produce the same diagnostic findings.

---

# 4. Read-Only and Security Architecture

## 4.1 Strict Read-Only Operation

EnvDoctor must never modify an inspected repository.

Forbidden operations include:

- Creating files.
- Editing files.
- Deleting files.
- Renaming files.
- Changing permissions.
- Installing dependencies.
- Running project scripts.
- Starting project services.
- Writing configuration files.
- Clearing caches.
- Modifying lockfiles.
- Applying suggested fixes.

The CLI may write reports to standard output.

It must not create report files within the inspected project.

## 4.2 No External Execution

The diagnostic engine must not use:

- `child_process`
- `exec`
- `execFile`
- `spawn`
- PowerShell execution
- `cmd.exe` execution
- npm execution
- package-manager execution
- version-manager execution
- project script execution

The testing process may execute EnvDoctor's own test files using Node.js.

Fixture-project scripts must never be executed or imported.

## 4.3 No Network Access

The diagnostic implementation must not use:

- `fetch`
- HTTP or HTTPS clients
- WebSockets
- DNS lookups
- External APIs
- Package registries
- AI services
- Telemetry endpoints

No network permission is required for the MVP's normal operation.

## 4.4 Filesystem Access

All rules must use a shared filesystem abstraction.

Individual rules must not independently perform unrestricted filesystem access.

The scanner may inspect only the approved files at the selected project root:

```text
package.json
package-lock.json
npm-shrinkwrap.json
pnpm-lock.yaml
yarn.lock
.env.example
.env
server.js
```

Access is rule-dependent:

- ED001 reads `package.json`.
- ED002 uses already parsed `package.json`.
- ED003 uses already parsed `package.json` and checks lockfile existence.
- ED004 scans `.env.example` and `.env` key names.
- ED005 uses already parsed `package.json` and may check `server.js` existence.

No recursive scanning.

No traversal of `node_modules`.

No traversal of `.git`.

No inspection of unrelated files.

## 4.5 Path Safety

The selected project root must be validated before scanning.

Requirements:

1. Resolve the supplied root path.
2. Verify that the root is an ordinary directory.
3. Reject unsafe path traversal.
4. Restrict inspection to approved root-level filenames.
5. Reject symbolic links and Windows reparse points for inspected files.
6. Never follow a project-controlled link outside the selected root.
7. Treat inaccessible or unsafe files as unknown when a rule depends on them.
8. Distinguish invalid scan targets from ordinary diagnostic findings.

Use appropriate filesystem metadata checks such as `lstat`.

Do not assume that string-prefix comparison alone is sufficient to establish path containment.

## 4.6 Bounded Reading

The implementation must use explicit limits.

Initial limits:

| Input | Maximum |
|---|---:|
| `package.json` | 1 MiB |
| `.env.example` | 256 KiB |
| `.env` | 256 KiB |
| SemVer requirement string | 256 characters |

Files exceeding supported limits must produce a safe unknown finding or scanner-level failure, as appropriate.

Never print oversized file contents.

## 4.7 Environment Privacy

The dotenv scanner must extract assignment key names only.

The implementation may necessarily consume underlying file bytes, but must not interpret, retain, compare, or serialize the value portion of assignments.

Once the assignment delimiter is reached, the scanner must skip bytes until the line boundary without constructing a value string.

Never expose:

- API tokens.
- Passwords.
- Secret keys.
- Connection strings.
- Complete dotenv lines.
- Raw dotenv file contents.

Errors and logs must contain only safe metadata.

## 4.8 Test Safety

Tests must:

- Treat fixture files as inert data.
- Never import fixture application code.
- Never run fixture scripts.
- Never install fixture dependencies.
- Never connect to a network.
- Verify that fixture files remain unchanged.
- Verify that dotenv values do not appear in findings or output.

Read-only tests should compare fixture file hashes before and after scanning.

---

# 5. Diagnostic Rules

## ED001 — Project Manifest Validation

### Files Inspected

```text
package.json
```

### Purpose

Determine whether the selected directory contains a readable, syntactically valid root Node.js project manifest.

### Logic

1. Check whether `package.json` exists at the selected root.
2. Reject symbolic links or unsafe file types.
3. Read the manifest within the configured size limit.
4. Parse it as strict JSON.
5. Verify that the top-level JSON value is a non-null object and not an array.
6. Return the parsed manifest to the shared scan context when valid.

### Classification

**Error — High confidence**

Emit when:

- JSON syntax is invalid.
- The top-level JSON value is `null`, an array, or a primitive.

**Unknown — Low confidence**

Emit when:

- The file is missing.
- The file cannot be read.
- The file exceeds the supported size.
- The file is a rejected symbolic link or unsafe file type.

**Pass**

Emit no finding when the manifest is valid.

### Evidence

Include:

- Safe error category.
- Relative source filename.
- Parsing position when safely available.

Do not include the complete malformed JSON text.

### Suggested Action

Correct the manifest syntax or confirm that the selected directory is the intended Node.js project root.

### Example Finding

```json
{
  "id": "ED001",
  "severity": "error",
  "confidence": "high",
  "title": "Invalid package.json",
  "evidence": {
    "problem": "JSON syntax error"
  },
  "sourceFile": "package.json",
  "suggestedAction": "Correct the JSON syntax in package.json and rerun EnvDoctor."
}
```

---

## ED002 — Node.js Engine Compatibility

### Files Inspected

```text
package.json
```

### Runtime Evidence

```js
process.version
```

### Purpose

Compare the project's declared Node.js engine requirement against the Node.js runtime currently executing EnvDoctor.

### Primary Severity

`warning`

### Supported Syntax

The dependency-free SemVer parser must support:

| Syntax | Example |
|---|---|
| Exact full versions | `22.4.1` |
| Full comparators | `>=20.0.0`, `<23.0.0`, `>20.0.0`, `<=22.0.0` |
| Partial `>=` comparators | `>=18`, `>=18.17` |
| Partial `<` comparators | `<21` |
| Comparator conjunctions | `>=18 <23` |
| Caret ranges | `^18`, `^22.2.0`, `^0.2.3` |
| Tilde ranges | `~20.11`, `~22.3.0` |
| X-ranges | `22.x`, `22.4.x`, `22.*`, `22` |
| Logical OR | `^18 \|\| >=20` |

Use standard SemVer numeric ordering.

### Partial Comparator Semantics

Implement these exact rules:

| Requirement | Interpretation |
|---|---|
| `>=18` | `>=18.0.0` |
| `>=18.17` | `>=18.17.0` |
| `<21` | `<21.0.0` |
| `<21.5` | `<21.5.0` |

For the MVP:

- `>18`
- `>18.17`
- `<=21`
- `<=21.5`

must return **unknown**.

The tool must not guess their intended partial-version semantics.

The fully specified forms `>18.0.0` and `<=21.0.0` remain supported.

### X-Range Semantics

| Requirement | Interpretation |
|---|---|
| `22` | `>=22.0.0 <23.0.0` |
| `22.x` | `>=22.0.0 <23.0.0` |
| `22.*` | `>=22.0.0 <23.0.0` |
| `22.4` | `>=22.4.0 <22.5.0` |
| `22.4.x` | `>=22.4.0 <22.5.0` |
| `*` | Any stable version |

Support lowercase and uppercase wildcard `x`.

Reject malformed wildcard placement.

### Caret Semantics

Examples:

| Requirement | Interpretation |
|---|---|
| `^18` | `>=18.0.0 <19.0.0` |
| `^22.2.0` | `>=22.2.0 <23.0.0` |
| `^0.2.3` | `>=0.2.3 <0.3.0` |
| `^0.0.3` | `>=0.0.3 <0.0.4` |

Major-zero caret behavior must be tested explicitly.

### Tilde Semantics

Examples:

| Requirement | Interpretation |
|---|---|
| `~20.11` | `>=20.11.0 <20.12.0` |
| `~22.3.0` | `>=22.3.0 <22.4.0` |
| `~22` | `>=22.0.0 <23.0.0` |

### Logical Operators

Whitespace-separated comparator expressions use AND semantics.

Example:

```text
>=18 <23
```

means both conditions must hold.

`||` uses OR semantics.

Example:

```text
^18 || >=20
```

means:

```text
(>=18.0.0 <19.0.0) OR (>=20.0.0)
```

An empty OR branch is invalid and must produce unknown.

### Unsupported Syntax

Return `unknown` for:

- Prerelease requirements.
- Build-metadata requirements.
- Hyphen ranges.
- npm dist-tags such as `latest`.
- Malformed comparator expressions.
- Unsupported partial `>` or `<=` comparators.
- Unsupported wildcard combinations.
- Non-string engine declarations.
- Empty engine requirement strings.
- Invalid numeric components.
- Unsafe or excessive numeric components.
- Inputs exceeding parser limits.

Do not reinterpret unsupported syntax as a wildcard.

### Logic

1. Obtain the parsed manifest from ED001.
2. Read `engines.node`.
3. If absent, emit no finding.
4. Parse the requirement using the supported grammar.
5. If unsupported or malformed, emit unknown.
6. Parse the detected runtime version.
7. Evaluate supported ranges.
8. If the runtime does not satisfy the requirement, emit a warning.
9. Otherwise, emit no finding.

Use integer comparison of major, minor, and patch components.

Do not compare versions as floating-point numbers.

### Classification

**Warning — High confidence**

A supported requirement is incompatible with the current runtime.

**Unknown — Low confidence**

The requirement or runtime cannot be evaluated safely.

**Pass**

The requirement is supported and satisfied.

**Skip**

No engine requirement is declared, or ED001 has already blocked manifest-dependent checks.

### Important Limitation

An engine mismatch is not automatically a proven startup failure.

The `engines` field can be advisory depending on package-manager configuration.

EnvDoctor must not promote this warning to an error without additional proven evidence.

### Evidence

Include:

- Declared requirement.
- Detected runtime.
- Whether the range was supported.

### Suggested Action

Use a compatible Node.js version or confirm the project's intended runtime with its maintainer.

---

## ED003 — Package-Manager Consistency

### Files Inspected

```text
package.json
package-lock.json
npm-shrinkwrap.json
pnpm-lock.yaml
yarn.lock
```

### Purpose

Identify inconsistencies between the declared package manager and the observed root lockfile family.

### Supported Package Managers

- npm
- pnpm
- Yarn

Unsupported managers must not be guessed.

### Logic

1. Read `packageManager` from the parsed root manifest.
2. Identify whether the declaration clearly specifies npm, pnpm, or Yarn.
3. Check the existence of the named root lockfiles.
4. Classify lockfiles by package-manager family.
5. Compare the declared manager against observed families.
6. Identify multiple lockfile families.
7. Return a conservative finding when a conflict is observed.

### Lockfile Families

| File | Family |
|---|---|
| `package-lock.json` | npm |
| `npm-shrinkwrap.json` | npm |
| `pnpm-lock.yaml` | pnpm |
| `yarn.lock` | Yarn |

`package-lock.json` and `npm-shrinkwrap.json` belong to the same npm family.

Their coexistence must not automatically be classified as a package-manager conflict.

### Classification

**Warning — Medium confidence**

Emit when:

- The declared package manager conflicts with the only observed lockfile family.
- Lockfiles from multiple package-manager families coexist.

**Unknown — Low confidence**

Emit when:

- A manager declaration is malformed or unsupported.
- Required file metadata cannot be inspected safely.
- The available evidence is ambiguous.

**Pass**

No supported conflict is found.

### Examples

**Warning:**

```text
packageManager = pnpm@9.12.0
package-lock.json exists
pnpm-lock.yaml absent
```

**Warning:**

```text
package-lock.json exists
yarn.lock exists
```

**No conflict by itself:**

```text
package-lock.json exists
npm-shrinkwrap.json exists
```

**No finding:**

```text
packageManager = npm@10.9.0
package-lock.json exists
```

**Insufficient evidence, no conflict finding:**

```text
packageManager absent
No supported lockfiles present
```

### Evidence

Include:

- Declared manager, if any.
- Observed lockfile names.
- Observed package-manager families.

Do not parse lockfile contents.

### Suggested Action

Confirm the intended package manager with the repository maintainer and review potentially stale lockfiles manually.

Never automatically delete or regenerate lockfiles.

---

## ED004 — Environment Key Coverage

### Files Inspected

```text
.env.example
.env
```

### Purpose

Identify differences between the environment variable key names shown in a template and those declared in a local dotenv file.

### Supported Syntax

Support:

```dotenv
KEY=value
export KEY=value
```

Also support:

- Blank lines.
- Comment lines.
- CRLF and LF line endings.
- Duplicate key names.
- Leading whitespace before supported assignments.

Accept key names matching:

```text
[A-Za-z_][A-Za-z0-9_]*
```

Values must never be parsed.

### Logic

1. Check whether `.env.example` exists.
2. If absent, skip the rule.
3. Safely extract key names from `.env.example`.
4. Check whether `.env` exists.
5. If `.env` is absent, emit exactly one warning.
6. If `.env` exists, safely extract its key names.
7. Compare the two key sets.
8. If template keys are missing locally, emit one aggregated warning.
9. Otherwise, emit no finding.

### Missing `.env` Behavior

When `.env.example` exists but `.env` is completely absent:

- Emit exactly one warning.
- Do not emit per-key findings.
- Do not claim the application will fail.
- Do not claim every template key is mandatory.
- Explain that configuration might come from the operating system, another file, or a deployment environment.

Example evidence:

```json
{
  "templatePresent": true,
  "localEnvPresent": false,
  "templateKeyCount": 3
}
```

### Case Matrix

| `.env.example` | `.env` | Expected |
|---|---|---|
| Present | Missing | One warning |
| Present | Present; keys missing | One aggregated warning |
| Present | Present; keys match | Pass |
| Missing | Present | Skip |
| Missing | Missing | Skip |
| Inaccessible | Any | Unknown |
| Present | Inaccessible | Unknown |
| Unsupported syntax | Relevant file | Unknown when comparison is unreliable |

### Aggregated Missing-Key Behavior

Example template:

```dotenv
API_URL=
API_TOKEN=
PORT=
```

Example local file:

```dotenv
API_URL=some-value
```

Expected:

One warning containing:

```json
{
  "missingKeys": [
    "API_TOKEN",
    "PORT"
  ]
}
```

Do not produce two separate findings.

Sort key names for deterministic output.

### Privacy Requirements

The scanner must:

- Extract only key names.
- Discard all bytes following the assignment delimiter until the next line boundary.
- Never construct value strings.
- Never compare values.
- Never store values.
- Never log values.
- Never display complete dotenv lines.
- Never serialize values into findings.

Malformed non-comment assignments should produce a safe unknown result when they prevent a reliable comparison.

### Classification

**Warning — Medium confidence**

A local `.env` file is missing, or template key names are absent from the local file.

**Unknown — Low confidence**

The relevant files cannot be safely interpreted.

**Pass**

Every supported template key is present locally.

**Skip**

No `.env.example` exists.

### Suggested Action

Check whether the named configuration variables are required and configure them manually through the project's supported configuration mechanism.

---

## ED005 — Requested npm Script Availability

### Files Inspected

```text
package.json
server.js
```

`server.js` is inspected for existence only when relevant to the `start` fallback.

### CLI Input

```text
--script <name>
```

### Purpose

Determine whether an explicitly requested npm script is declared or covered by an npm behavior that EnvDoctor has deliberately modeled.

The diagnostic target is a normal:

```text
npm run <name>
```

operation.

EnvDoctor never executes the requested script.

### Basic Logic

1. If `--script` is absent, skip ED005.
2. Obtain the parsed manifest from ED001.
3. Inspect `scripts`.
4. If the requested script is declared with a valid string command, pass the declaration check.
5. Otherwise, apply only the explicitly supported npm special cases.
6. Emit an error only when the requested operation is conclusively unavailable under the modeled behavior.
7. Emit unknown when npm behavior cannot be established safely.

A declared script is not proof that its command will execute successfully.

### npm Special-Case Behaviors

| Behavior | Treatment |
|---|---|
| Ordinary declared script | Pass |
| Missing ordinary script | Error |
| `pre<name>` without `<name>` | Does not substitute for the main script |
| `post<name>` without `<name>` | Does not substitute for the main script |
| `start` declared | Pass |
| `start` absent; root `server.js` exists | Recognize documented `node server.js` fallback; no error |
| `start` absent; root `server.js` absent | Error under the modeled npm start behavior |
| `restart` declared | Pass |
| `restart` absent; `start` and/or `stop` declared | Unknown; lifecycle fallback exists, but execution behavior is not verified |
| `restart` absent; neither `start` nor `stop` declared | Unknown; needs checking |
| `stop` declared | Pass |
| `stop` absent | Unknown; no default script is documented, but command outcome needs checking |
| `test` declared | Pass |
| `test` absent | Error for the modeled ordinary npm test operation |
| `env` declared | Pass; project declaration takes precedence |
| `env` absent | Recognize npm's documented built-in behavior; no error |
| `--if-present` | Outside modeled CLI scope |
| `binding.gyp` install fallback | Documented npm behavior, outside ED005 scope |
| Workspace-specific scripts | Outside MVP scope |

### npm Behavior Notes

#### Start

npm documents that an absent `scripts.start` can fall back to:

```text
node server.js
```

Therefore:

- A declared `start` script passes.
- An absent declaration with an ordinary root `server.js` file does not justify an error.
- An absent declaration with no root `server.js` produces an error under the documented fallback model.

Do not execute `server.js`.

#### Restart

npm documents lifecycle behavior involving `restart`, `start`, and `stop`.

Because EnvDoctor does not inspect npm configuration or execute npm, fallback cases without a declared `restart` script are classified as unknown for the MVP.

Version-specific details not established by documentation must be labeled:

**needs checking**

#### Stop

npm documents no default `stop` script.

However, the exact exit behavior of an absent stop script across targeted npm versions is not established by this specification.

Classification:

`unknown`

Documentation status:

**needs checking**

#### Test

npm documents `npm test` as an operation that runs the declared `test` script.

No general automatic `test.js` fallback is part of the modeled behavior.

Therefore, with `scripts.test` absent:

**Expected severity: error**

A generated placeholder script is different from a missing script. EnvDoctor must not execute or judge the placeholder's command body.

#### Env

npm documents special behavior for:

```text
npm run env
```

A project-defined `env` script can override that behavior.

EnvDoctor must only recognize this declaration behavior. It must never execute `npm run env` or reveal environment variables.

#### Pre/Post Hooks

The existence of:

```text
predev
postdev
```

does not establish that:

```text
dev
```

is available.

For an ordinary missing `dev` script, emit an error.

### Classification

**Error — High confidence**

A requested ordinary script is definitely absent.

This also applies to the modeled `start` case where neither a declared start script nor the documented root fallback file exists.

**Unknown — Low confidence**

The requested behavior is affected by an unverified special case or malformed script declaration.

**Pass**

A valid requested script declaration exists, or an explicitly recognized fallback covers the request.

**Skip**

No `--script` argument is provided.

### Evidence

Include:

- Requested script name.
- Available script names.
- Relevant fallback file existence when applicable.
- A safe explanation of the classification.

Do not include script command bodies.

### Suggested Action

Use a declared script, review the repository's startup instructions, or confirm the intended command with its maintainer.

---

# 6. Broken Fixture Projects

Each diagnostic rule must have at least one dedicated broken fixture.

Fixtures are static data.

No fixture application code may be executed or imported.

## 6.1 Fixture Directory Layout

```text
tests/
└── fixtures/
    ├── ed001-invalid-manifest/
    │   └── package.json
    │
    ├── ed002-node-mismatch/
    │   └── package.json
    │
    ├── ed003-manager-mismatch/
    │   ├── package.json
    │   └── package-lock.json
    │
    ├── ed004-env-key-mismatch/
    │   ├── package.json
    │   ├── .env.example
    │   └── .env
    │
    ├── ed004-env-file-missing/
    │   ├── package.json
    │   └── .env.example
    │
    ├── ed005-missing-script/
    │   └── package.json
    │
    ├── ed005-start-fallback/
    │   ├── package.json
    │   └── server.js
    │
    ├── ed005-restart-fallback/
    │   └── package.json
    │
    └── valid-node-project/
        └── package.json
```

The five primary broken fixtures are the `ed001` through `ed005` directories.

Additional fixtures cover edge cases and negative controls.

## 6.2 ED001 Fixture — Invalid Manifest

Path:

```text
tests/fixtures/ed001-invalid-manifest/package.json
```

Contents:

```json
{
  "name": "broken-manifest",
  "scripts": {
    "dev": "node app.js",
  }
}
```

Expected finding:

```text
ID: ED001
Severity: error
Confidence: high
```

Reason:

The trailing comma makes the JSON invalid.

Other manifest-dependent rules must not generate speculative errors.

## 6.3 ED002 Fixture — Node Version Mismatch

Path:

```text
tests/fixtures/ed002-node-mismatch/package.json
```

Contents:

```json
{
  "name": "node-mismatch",
  "private": true,
  "engines": {
    "node": ">=22.0.0"
  }
}
```

Test runtime injection:

```text
v20.11.1
```

Expected finding:

```text
ID: ED002
Severity: warning
Confidence: high
```

Tests must inject the runtime value through the diagnostic context.

Do not modify global process state.

## 6.4 ED003 Fixture — Package Manager Mismatch

Path:

```text
tests/fixtures/ed003-manager-mismatch/package.json
```

Contents:

```json
{
  "name": "manager-mismatch",
  "private": true,
  "packageManager": "pnpm@9.12.0"
}
```

Path:

```text
tests/fixtures/ed003-manager-mismatch/package-lock.json
```

Contents:

```json
{
  "name": "manager-mismatch",
  "lockfileVersion": 3,
  "packages": {}
}
```

No `pnpm-lock.yaml` is present.

Expected finding:

```text
ID: ED003
Severity: warning
Confidence: medium
```

Reason:

The declared package manager and observed lockfile family disagree.

This does not prove that installation is impossible.

## 6.5 ED004 Fixture — Environment Key Mismatch

Path:

```text
tests/fixtures/ed004-env-key-mismatch/package.json
```

Contents:

```json
{
  "name": "env-key-mismatch",
  "private": true
}
```

Path:

```text
tests/fixtures/ed004-env-key-mismatch/.env.example
```

Contents:

```dotenv
API_BASE_URL=
API_TOKEN=
PORT=
```

Path:

```text
tests/fixtures/ed004-env-key-mismatch/.env
```

Contents:

```dotenv
API_BASE_URL=NON_SECRET_TEST_SENTINEL
PORT=
```

Expected finding:

```text
ID: ED004
Severity: warning
Confidence: medium
Missing keys: API_TOKEN
```

The sentinel value must not appear in:

- Findings.
- Human-readable output.
- JSON output.
- Standard error.
- Test diagnostics.
- Captured exceptions.

## 6.6 ED004 Fixture — Entire `.env` Missing

Path:

```text
tests/fixtures/ed004-env-file-missing/package.json
```

Contents:

```json
{
  "name": "env-file-missing",
  "private": true
}
```

Path:

```text
tests/fixtures/ed004-env-file-missing/.env.example
```

Contents:

```dotenv
API_BASE_URL=
API_TOKEN=
PORT=
```

Do not create `.env` in this fixture.

Expected:

```text
ID: ED004
Severity: warning
Confidence: medium
Findings emitted: exactly 1
```

No per-key missing warnings.

## 6.7 ED005 Fixture — Missing Script

Path:

```text
tests/fixtures/ed005-missing-script/package.json
```

Contents:

```json
{
  "name": "missing-script",
  "private": true,
  "scripts": {
    "build": "node build.js"
  }
}
```

CLI request:

```text
--script dev
```

Expected finding:

```text
ID: ED005
Severity: error
Confidence: high
```

Reason:

The ordinary `dev` script is not declared.

## 6.8 ED005 Fixture — Start Fallback

Path:

```text
tests/fixtures/ed005-start-fallback/package.json
```

Contents:

```json
{
  "name": "start-fallback",
  "private": true,
  "scripts": {}
}
```

Path:

```text
tests/fixtures/ed005-start-fallback/server.js
```

Contents:

```js
// Inert fixture used only for file-existence checks.
// Never execute or import this file.
```

CLI request:

```text
--script start
```

Expected:

No error.

The file's existence satisfies the modeled npm start fallback.

## 6.9 ED005 Fixture — Restart Fallback

Path:

```text
tests/fixtures/ed005-restart-fallback/package.json
```

Contents:

```json
{
  "name": "restart-fallback",
  "private": true,
  "scripts": {
    "start": "node app.js",
    "stop": "node stop.js"
  }
}
```

CLI request:

```text
--script restart
```

Expected:

```text
ID: ED005
Severity: unknown
Confidence: low
```

Reason:

A documented lifecycle fallback may apply, but effective execution behavior is not verified.

The tool must not report a confirmed missing-script error.

## 6.10 Valid Project Fixture

Path:

```text
tests/fixtures/valid-node-project/package.json
```

Contents:

```json
{
  "name": "valid-node-project",
  "private": true,
  "engines": {
    "node": ">=18.18.0"
  },
  "scripts": {
    "dev": "node app.js"
  }
}
```

The valid project is used for negative-control tests.

---

# 7. Required Automated Tests

## 7.1 General Requirements

Use the Node.js standard test runner:

```powershell
node --test
```

Tests must not require external dependencies.

Every diagnostic rule must be developed using this order:

1. Create its fixture.
2. Write its expected failing test.
3. Run the test.
4. Confirm that it fails for the intended missing behavior.
5. Implement the rule.
6. Run the test again.
7. Add negative-control and edge-case tests.
8. Run the complete existing test suite.

A test must not be rewritten merely to make an incorrect implementation pass.

## 7.2 ED001 Tests

Required cases:

1. Valid manifest object: pass.
2. Invalid JSON: error.
3. Top-level array: error.
4. Top-level `null`: error.
5. Top-level primitive: error.
6. Missing manifest: unknown.
7. Inaccessible manifest: unknown.
8. Oversized manifest: unknown.
9. Invalid manifest blocks dependent rules.
10. Parsing failures do not expose raw file contents.

## 7.3 ED002 Tests

Use table-driven tests.

| Requirement | Detected Runtime | Expected |
|---|---|---|
| `22.4.1` | `v22.4.1` | Pass |
| `22.4.1` | `v22.4.2` | Warning |
| `>=20.0.0` | `v22.4.1` | Pass |
| `<22.0.0` | `v22.4.1` | Warning |
| `>=20.0.0 <23.0.0` | `v22.4.1` | Pass |
| `>=18` | `v18.18.0` | Pass |
| `>=18` | `v17.9.1` | Warning |
| `>=18.17` | `v18.16.0` | Warning |
| `>=18.17` | `v18.17.0` | Pass |
| `<21` | `v20.11.0` | Pass |
| `<21` | `v21.0.0` | Warning |
| `>18` | `v20.11.0` | Unknown |
| `<=21` | `v20.11.0` | Unknown |
| `>18.0.0` | `v18.0.1` | Pass |
| `<=21.0.0` | `v21.0.1` | Warning |
| `^22.2.0` | `v22.4.1` | Pass |
| `^22.2.0` | `v23.0.0` | Warning |
| `^0.2.3` | `v0.3.0` | Warning |
| `^0.0.3` | `v0.0.4` | Warning |
| `^18 \|\| >=20` | `v18.18.0` | Pass |
| `^18 \|\| >=20` | `v19.5.0` | Warning |
| `^18 \|\| >=20` | `v20.11.0` | Pass |
| `~20.11` | `v20.11.9` | Pass |
| `~20.11` | `v20.12.0` | Warning |
| `~22.3.0` | `v22.3.9` | Pass |
| `~22.3.0` | `v22.4.0` | Warning |
| `22.x` | `v22.9.0` | Pass |
| `22.4.x` | `v22.5.0` | Warning |
| `22.*` | `v22.8.1` | Pass |
| `22` | `v22.8.1` | Pass |
| `>=20.0.0 <22.0.0 \|\| >=23.0.0` | `v23.2.0` | Pass |
| `20.0.0 - 22.0.0` | `v21.0.0` | Unknown |
| `latest` | `v22.4.1` | Unknown |
| `^22.0.0-beta.1` | `v22.4.1` | Unknown |

Additional mandatory tests:

- Exact lower boundary.
- Exact upper boundary.
- Zero-major caret bounds.
- Partial comparator bounds.
- Unsupported partial operators.
- Invalid leading zeros.
- Negative or nonnumeric components.
- Missing `engines.node`.
- Non-string `engines.node`.
- Empty requirement.
- Empty OR branches.
- Oversized expressions.
- Runtime version injection.

Unsupported syntax must never silently pass.

## 7.4 ED003 Tests

Required cases:

1. Declared npm with npm lockfile: pass.
2. Declared pnpm with pnpm lockfile: pass.
3. Declared Yarn with Yarn lockfile: pass.
4. Declared pnpm with only npm lockfile: warning.
5. Declared npm with only Yarn lockfile: warning.
6. Multiple manager lockfile families: warning.
7. `package-lock.json` plus `npm-shrinkwrap.json`: no automatic conflict.
8. No package-manager declaration: no unsupported inference.
9. No lockfiles: no invented conflict.
10. Unsupported manager declaration: unknown.
11. Unreadable lockfile metadata: unknown when necessary.
12. No lockfile contents are parsed.

## 7.5 ED004 Tests

Required cases:

1. `.env` completely absent: exactly one warning.
2. Three missing keys: one aggregated warning.
3. Both files absent: skip.
4. `.env.example` absent: skip.
5. Matching keys: pass.
6. CRLF handling: correct extraction.
7. Comment handling: correct extraction.
8. `export KEY=value`: correct extraction.
9. Duplicate keys: no duplicate reports.
10. Unsupported assignment syntax: unknown when comparison is unreliable.
11. Unreadable template: unknown.
12. Unreadable local file: unknown.
13. Secret sentinel never appears in findings.
14. Secret sentinel never appears in human-readable output.
15. Secret sentinel never appears in JSON output.
16. Secret sentinel never appears in captured errors.
17. Values are never used in comparisons.

## 7.6 ED005 Tests

| # | Scenario | Exact Expected Result |
|---|---|---|
| 1 | Declared ordinary `dev` script | Pass |
| 2 | Missing ordinary `dev` script | Error |
| 3 | `predev` exists but `dev` absent | Error |
| 4 | `postdev` exists but `dev` absent | Error |
| 5 | `start` absent; root `server.js` exists | Pass |
| 6 | `start` absent; root `server.js` absent | **Error** |
| 7 | `restart` absent; `start` exists | Unknown |
| 8 | `restart` declared | Pass |
| 9 | `stop` absent | Unknown — needs checking |
| 10 | `test` declared | Pass |
| 11 | `test` absent | **Error** |
| 12 | `env` absent | Pass through documented built-in behavior |
| 13 | `env` declared | Pass |
| 14 | No `--script` argument | Skip |
| 15 | Malformed `scripts` object | Unknown |

Additional tests:

- Requested script names are treated as data, never executed.
- Script command bodies are not interpreted.
- Fixture scripts are never executed.
- `server.js` is checked for existence only.
- A symlinked `server.js` is not treated as a safe confirmed fallback.
- No npm configuration is modified.
- No subprocesses are launched.

### ED005 Test Interpretation Notes

**Test 6:** `error`.

The modeled npm start behavior requires either a declared start script or its documented root fallback file. Neither is present.

**Test 11:** `error`.

The modeled npm test operation requires a declared test script. No general automatic test-file fallback is assumed.

Version-specific behavior outside the documented model must be marked **needs checking** rather than guessed.

## 7.7 Read-Only Tests

Verify:

1. Scanning does not modify fixture files.
2. Scanning does not create files.
3. Scanning does not delete files.
4. Scanning does not change permissions.
5. Scanning does not run npm.
6. Scanning does not execute project scripts.
7. Scanning does not import fixture application code.
8. Scanning does not access the network.
9. Scanning does not follow unsafe links.
10. Scanning does not read unapproved project files.
11. Scanning does not expose dotenv values.

Use before-and-after fixture hashes where applicable.

## 7.8 Compatibility Tests

Verify behavior on Node.js 18.18.0 when that runtime is available.

Also test on at least one currently supported Node.js LTS release.

If a runtime is unavailable, report that compatibility as unverified.

Do not claim compatibility from syntax inspection alone.

---

# 8. CLI Specification

## 8.1 Commands

Supported commands:

```powershell
node src/cli.js scan .
node src/cli.js scan . --script dev
node src/cli.js scan . --json
node src/cli.js scan . --script dev --json
```

The CLI must support Windows absolute paths.

Example:

```powershell
node src/cli.js scan "C:\Projects\sample-app" --script dev
```

## 8.2 Argument Validation

Accepted arguments:

```text
scan <project-path>
--script <name>
--json
```

Invalid usage must produce a clear error.

Examples:

- Missing project path.
- Unsupported command.
- Missing value after `--script`.
- Unknown CLI option.
- Duplicate incompatible arguments.

Do not interpret a script name as a shell command.

## 8.3 Exit Codes

| Exit Code | Meaning |
|---|---|
| `0` | Scan completed without confirmed errors |
| `1` | At least one confirmed error finding |
| `2` | Invalid CLI usage or scanner-level failure |

Warnings and unknown findings do not automatically cause exit code `1`.

A scanner-level failure must not be disguised as a successful scan.

## 8.4 Output Guarantees

- Findings appear in deterministic rule order.
- Source paths in findings are relative to the scanned root.
- Human-readable output identifies severity without depending on color.
- JSON output contains exactly one valid JSON object.
- In `--json` mode, stdout contains no banners or progress text.
- Handled failures in JSON mode must also produce valid JSON.
- Sensitive values must never appear in output.
- Output must not claim that files were modified.

---

# 9. Sample CLI Output

## 9.1 Sample Project

Assume the selected directory is:

```text
C:\Projects\sample-app
```

Its `package.json` contains:

```json
{
  "name": "sample-app",
  "private": true,
  "engines": {
    "node": ">=22.0.0"
  },
  "packageManager": "npm@10.9.0",
  "scripts": {
    "dev": "node app.js"
  }
}
```

Additional conditions:

- EnvDoctor's current runtime is `v20.11.0`.
- `package-lock.json` exists.
- `.env.example` does not exist.
- The requested script is `dev`.

## 9.2 Command

```powershell
node src/cli.js scan C:\Projects\sample-app --script dev
```

## 9.3 Human-Readable Output

```text
EnvDoctor 0.1.0
Project: C:\Projects\sample-app
Mode: READ ONLY
Detected Node.js: v20.11.0

[PASS]    ED001  package.json is valid

[WARNING] ED002  Node.js engine mismatch
          Required: >=22.0.0
          Detected: v20.11.0
          Source: package.json
          Confidence: high
          Action: Use a Node.js version satisfying
                  the project's declared requirement.

[PASS]    ED003  No package-manager conflict detected

[SKIP]    ED004  No .env.example template found

[PASS]    ED005  Requested script "dev" is declared

Summary:
  Errors:   0
  Warnings: 1
  Unknown:  0

No files modified.
```

This report does not claim the project is runnable.

`PASS` means only that the relevant static check passed.

## 9.4 JSON Command

```powershell
node src/cli.js scan C:\Projects\sample-app --script dev --json
```

## 9.5 JSON Output

```json
{
  "schemaVersion": "1.0.0",
  "tool": "envdoctor",
  "readOnly": true,
  "project": "C:\\Projects\\sample-app",
  "findings": [
    {
      "id": "ED002",
      "severity": "warning",
      "confidence": "high",
      "title": "Node.js engine mismatch",
      "evidence": {
        "required": ">=22.0.0",
        "detected": "v20.11.0"
      },
      "sourceFile": "package.json",
      "suggestedAction": "Use a Node.js version satisfying the project's declared requirement."
    }
  ],
  "summary": {
    "errors": 0,
    "warnings": 1,
    "unknown": 0
  }
}
```

## 9.6 JSON Failure Example

For invalid CLI usage, stdout must still be valid JSON when `--json` was requested.

Example:

```json
{
  "schemaVersion": "1.0.0",
  "tool": "envdoctor",
  "readOnly": true,
  "project": null,
  "findings": [],
  "summary": {
    "errors": 0,
    "warnings": 0,
    "unknown": 0
  },
  "failure": {
    "code": "INVALID_ARGUMENTS",
    "message": "A project directory is required."
  }
}
```

Exit code:

```text
2
```

The `failure` property is reserved for CLI or scanner-level failures, not ordinary rule findings.

---

# 10. Repository Folder Structure

```text
envdoctor/
│
├── src/
│   ├── cli.js
│   │
│   ├── core/
│   │   ├── types.js
│   │   ├── scanner.js
│   │   ├── filesystem.js
│   │   ├── env-key-scanner.js
│   │   └── version-range.js
│   │
│   ├── rules/
│   │   ├── ed001-manifest.js
│   │   ├── ed002-node-version.js
│   │   ├── ed003-package-manager.js
│   │   ├── ed004-env-keys.js
│   │   └── ed005-scripts.js
│   │
│   └── reporters/
│       ├── text.js
│       └── json.js
│
├── tests/
│   ├── fixtures/
│   │   ├── ed001-invalid-manifest/
│   │   ├── ed002-node-mismatch/
│   │   ├── ed003-manager-mismatch/
│   │   ├── ed004-env-key-mismatch/
│   │   ├── ed004-env-file-missing/
│   │   ├── ed005-missing-script/
│   │   ├── ed005-start-fallback/
│   │   ├── ed005-restart-fallback/
│   │   └── valid-node-project/
│   │
│   ├── rules/
│   │   ├── ed001.test.js
│   │   ├── ed002.test.js
│   │   ├── ed003.test.js
│   │   ├── ed004.test.js
│   │   └── ed005.test.js
│   │
│   ├── cli.test.js
│   ├── readonly.test.js
│   └── compatibility.test.js
│
├── package.json
├── README.md
├── .gitignore
├── LICENSE
└── SPEC.md
```

## 10.1 Module Responsibilities

### `src/cli.js`

- Parse CLI arguments.
- Validate usage.
- Invoke the scanner.
- Select the reporter.
- Set the process exit code.
- Avoid mixing logs with JSON output.

### `src/core/types.js`

- Document shared JSDoc contracts.
- Provide stable severity and confidence constants if useful.
- Avoid runtime complexity.

### `src/core/scanner.js`

- Validate the selected project.
- Establish the shared scan context.
- Execute registered rules.
- Enforce rule order.
- Aggregate findings.
- Calculate summary counts.

### `src/core/filesystem.js`

- Provide bounded read-only file operations.
- Restrict inspection to approved files.
- Reject unsafe paths and links.
- Provide safe file-existence checks.
- Never write to disk.

### `src/core/env-key-scanner.js`

- Extract dotenv assignment key names.
- Skip assignment values without retaining them.
- Support the defined syntax subset.
- Report unsupported syntax safely.

### `src/core/version-range.js`

- Parse supported SemVer syntax.
- Expand supported ranges into comparable numeric boundaries.
- Evaluate AND/OR conditions.
- Return an explicit unsupported result when parsing fails.

### `src/rules/*.js`

Each file implements one diagnostic rule.

Rules must not:

- Execute project code.
- Make network requests.
- Write files.
- Bypass the shared filesystem abstraction.

### `src/reporters/text.js`

Generate readable terminal output.

### `src/reporters/json.js`

Generate deterministic, versioned JSON output.

---

# 11. Verification and Acceptance Criteria

## 11.1 Functional Acceptance

The MVP is acceptable only when:

- All five rules are implemented.
- Every rule has a broken fixture.
- Every rule has automated tests.
- Valid project cases are tested.
- Unsupported conditions produce unknown rather than speculative errors.
- ED002 handles all required supported SemVer forms.
- ED002 handles partial comparators as specified.
- ED003 detects supported lockfile-family conflicts.
- ED004 aggregates missing environment keys.
- ED004 emits exactly one warning when `.env` is missing.
- ED005 implements only documented or explicitly conservative special cases.
- ED005 tests 6 and 11 have the exact expected error classification.
- Human-readable output works.
- `--json` output works.
- Exit codes follow the specification.

## 11.2 Safety Acceptance

- No inspected project files are modified.
- No project scripts are executed.
- No fixture scripts are executed.
- No subprocess-based diagnostics are used.
- No network calls occur.
- No dotenv values enter findings or output.
- No unsafe filesystem links are followed.
- No unapproved files are inspected.
- No automatic fixes are applied.

## 11.3 Engineering Acceptance

- JavaScript ESM only.
- JSDoc contracts.
- No build step.
- No external dependencies.
- Node.js 18.18.0 compatibility is tested when available.
- Tests are deterministic.
- Output schemas are documented.
- Rule behavior is documented.
- Known limitations are disclosed.
- No unsupported claims of successful setup or execution.

## 11.4 Documentation Acceptance

The README must explain:

1. What EnvDoctor does.
2. What it does not do.
3. Its minimum Node.js version.
4. The distinction between runtime compatibility and runtime availability.
5. How to scan a project.
6. How to request a script check.
7. How to use `--json`.
8. The five diagnostic rules.
9. Severity and confidence meanings.
10. The strict read-only guarantee.
11. Environment-variable privacy.
12. Unsupported SemVer syntax.
13. npm special-case assumptions.
14. Supported and unverified platform behavior.
15. How to run EnvDoctor's tests.

## 11.5 Success Measures

After implementation, evaluate EnvDoctor with real setup problems.

Initial targets:

- At least five developers testing the tool.
- At least five real setup-failure cases collected.
- At least 80% correct or explicitly uncertain classifications across the validated fixture set.
- No known false error classifications.
- Zero project modifications.
- Zero secret-value disclosures.

These are validation targets, not achieved results.

---

# 12. Technical References

The following official documentation forms the reference basis for the rule definitions.

### Node.js

- Node.js 18 test runner:
  https://nodejs.org/download/release/v18.18.0/docs/api/test.html

- Node.js ECMAScript modules:
  https://nodejs.org/download/release/v18.18.0/docs/api/esm.html

- Node.js release information:
  https://nodejs.org/en/about/previous-releases

### npm

- `package.json`:
  https://docs.npmjs.com/cli/v10/configuring-npm/package-json/

- npm SemVer behavior:
  https://github.com/npm/node-semver#ranges

- npm run:
  https://docs.npmjs.com/cli/v10/commands/npm-run/

- npm start:
  https://docs.npmjs.com/cli/v10/commands/npm-start/

- npm test:
  https://docs.npmjs.com/cli/v10/commands/npm-test/

- npm stop:
  https://docs.npmjs.com/cli/v10/commands/npm-stop/

- npm restart:
  https://docs.npmjs.com/cli/v10/commands/npm-restart/

- npm lifecycle scripts:
  https://docs.npmjs.com/cli/v10/using-npm/scripts/

### Reference Policy

The implementation must not assume that every npm version behaves identically.

Where the documented behavior is insufficient to justify a conclusive diagnosis, report unknown and document the assumption as:

**needs checking**

Do not execute npm against inspected projects to resolve uncertainty.

---

# 13. Antigravity Build Prompt

## ROLE

You are a senior JavaScript engineer working inside Google Antigravity.

Your task is to implement the EnvDoctor MVP exactly as defined in this `SPEC.md`.

You are responsible for:

- Architecture.
- Implementation.
- Test-first development.
- Read-only safety.
- Windows-first behavior.
- Deterministic diagnostics.
- Documentation.
- Accurate verification reporting.

Do not invent features or change product requirements.

## AUTHORITATIVE SPECIFICATION

The entire `SPEC.md` is the authoritative implementation contract.

Implement exactly:

- ED001
- ED002
- ED003
- ED004
- ED005

Do not add diagnostic rules beyond these five.

## FIXED TECHNICAL REQUIREMENTS

- Plain JavaScript.
- ESM modules.
- JSDoc annotations.
- Minimum Node.js version: 18.18.0.
- No build step.
- No external runtime dependencies.
- No external testing dependencies.
- Windows first.
- Strictly read-only project inspection.
- No project modification.
- No package installation.
- No project script execution.
- No fixture script execution.
- No network calls.
- No AI APIs.
- No telemetry.
- No automatic fixes.
- No subprocess-based diagnostics.
- No scope expansion.
- `--json` support from Milestone 1.

## ABSOLUTE PROHIBITIONS

You MUST NOT:

1. Add dependencies without explicit permission.
2. Install dependencies.
3. Make network calls.
4. Add AI API integrations.
5. Execute project scripts.
6. Execute fixture-project scripts.
7. Import fixture application code.
8. Run npm commands inside inspected projects.
9. Spawn tools to inspect the development environment.
10. Add automatic repair functionality.
11. Modify inspected project files.
12. Read or retain dotenv values.
13. Log secrets.
14. Traverse unrelated directories.
15. Add a web dashboard.
16. Add a database.
17. Add a backend service.
18. Add cloud infrastructure.
19. Add support for other languages.
20. Add recursive workspace discovery.
21. Add unrequested diagnostic rules.
22. Perform unrelated refactoring.
23. Push commits without permission.
24. Publish packages without permission.
25. Release binaries without permission.
26. Claim tests passed without running them.

## UNIVERSAL MILESTONE PROTOCOL

There are exactly seven implementation milestones.

Before EVERY milestone:

1. STOP.
2. Present a milestone-specific plan.
3. List the files you intend to create or modify.
4. List the tests you intend to write.
5. Identify possible safety concerns.
6. List the exact commands you intend to execute.
7. Explain how the work will be verified.
8. Wait for explicit user approval.

Do not modify files before approval.

After approval:

1. Implement only the approved milestone.
2. Follow the required test-first sequence.
3. Run relevant tests.
4. Run regression tests.
5. Inspect the resulting changes.
6. Report the actual outcomes.
7. STOP.

Do not automatically proceed to the next milestone.

## MANDATORY TEST-FIRST RULE

For every diagnostic rule, the sequence is mandatory:

1. Create the fixture.
2. Write the failing test.
3. Execute the test.
4. Confirm the expected failure is caused by missing behavior.
5. Implement the rule.
6. Rerun the test.
7. Add edge-case tests.
8. Run the full existing test suite.

Do not implement a rule before its fixture and failing test exist.

Tests may execute EnvDoctor's own test code.

Tests must never execute code belonging to a fixture project.

---

## MILESTONE 1 — Project Scaffold and Rule Interface

### Objective

Create the project structure, shared contracts, safe filesystem abstraction, and minimal CLI.

### Before Implementation

STOP and present:

- Proposed folder structure.
- Proposed JSDoc interfaces.
- Read-only filesystem design.
- CLI argument-handling design.
- JSON schema design.
- Tests to be written.
- Exact commands to run.

Wait for approval.

### Implementation Requirements

Create:

- ESM project scaffold.
- `package.json`.
- `src/cli.js`.
- Shared JSDoc types.
- Scanner interface.
- Empty rule registry.
- Read-only filesystem abstraction.
- Minimal terminal reporter.
- Minimal JSON reporter.
- CLI argument parser.
- Exit-code definitions.

The initial JSON reporter must produce valid output even when no rules are registered.

### Required Tests

- CLI accepts `scan <path>`.
- CLI recognizes `--json`.
- CLI recognizes `--script`.
- Invalid arguments are handled.
- JSON output follows the versioned schema.
- JSON stdout contains only JSON.
- No project writes occur.
- Unsafe paths are rejected.
- No project scripts are executed.

### Restrictions

Do not implement ED001–ED005 in this milestone.

Do not add external dependencies.

### Completion

Run approved tests.

Report:

1. Files created.
2. Tests written.
3. Tests executed.
4. Pass/fail counts.
5. Remaining limitations.
6. Git status.

STOP.

---

## MILESTONE 2 — ED001: Manifest Validation

### Objective

Implement manifest validation with accurate error and unknown classifications.

### Before Implementation

STOP and present the plan.

Wait for approval.

### Required Sequence

1. Create `ed001-invalid-manifest`.
2. Create the valid-manifest negative control.
3. Write failing ED001 tests.
4. Execute the tests.
5. Demonstrate the intended failure.
6. Implement ED001.
7. Verify valid and invalid JSON.
8. Verify top-level object requirements.
9. Verify missing and inaccessible files.
10. Verify that malformed manifests block dependent rules.
11. Verify that raw file contents are not exposed.
12. Run the complete test suite.

### Completion

Report actual results and STOP.

---

## MILESTONE 3 — ED002: Node.js Engine Compatibility

### Objective

Implement the dependency-free SemVer subset parser and ED002.

### Before Implementation

STOP and present:

- Parser grammar.
- Supported operators.
- Unsupported operators.
- Partial-comparator rules.
- Boundary-handling approach.
- Test matrix.
- Files to change.
- Exact test commands.

Wait for approval.

### Required Sequence

1. Create `ed002-node-mismatch`.
2. Write table-driven failing tests.
3. Cover exact versions.
4. Cover full comparators.
5. Cover `>=18`.
6. Cover `>=18.17`.
7. Cover `<21`.
8. Cover unsupported partial `>` and `<=`.
9. Cover comparator conjunctions.
10. Cover caret ranges.
11. Cover zero-major caret behavior.
12. Cover tilde ranges.
13. Cover `~20.11`.
14. Cover x-ranges.
15. Cover `||`.
16. Cover `^18 || >=20`.
17. Cover malformed and unsupported syntax.
18. Demonstrate failing tests before implementation.
19. Implement `version-range.js`.
20. Implement ED002.
21. Verify warning, unknown, pass, and skip behavior.
22. Run the complete test suite.

### Constraints

- No SemVer dependency.
- No external execution.
- No version-manager probing.
- Use injected runtime versions in tests.
- Never guess unsupported range semantics.

### Completion

Report actual results and STOP.

---

## MILESTONE 4 — ED003: Package-Manager Consistency

### Objective

Implement root-level package-manager and lockfile-family consistency checks.

### Before Implementation

STOP and present the plan.

Wait for approval.

### Required Sequence

1. Create `ed003-manager-mismatch`.
2. Write failing ED003 tests.
3. Demonstrate the intended test failure.
4. Implement ED003.
5. Verify npm detection.
6. Verify pnpm detection.
7. Verify Yarn detection.
8. Verify package-lock handling.
9. Verify npm-shrinkwrap handling.
10. Verify conflicting lockfile families.
11. Verify absent manager declarations.
12. Verify unsupported manager declarations.
13. Verify unreadable metadata handling.
14. Verify lockfile contents are never parsed.
15. Run the complete test suite.

### Constraints

- Do not install packages.
- Do not execute package managers.
- Do not delete lockfiles.
- Do not rewrite lockfiles.
- Do not claim a mismatch proves installation failure.

### Completion

Report actual results and STOP.

---

## MILESTONE 5 — ED004: Environment Key Coverage

### Objective

Implement safe environment key comparison without retaining values.

### Before Implementation

STOP and present:

- Key-only parser design.
- Handling of assignment delimiters.
- Handling of CRLF and comments.
- Missing-file behavior.
- Privacy tests.
- Exact commands to run.

Wait for approval.

### Required Sequence

1. Create `ed004-env-key-mismatch`.
2. Create `ed004-env-file-missing`.
3. Write failing ED004 tests.
4. Demonstrate the expected failure.
5. Implement the key-only scanner.
6. Implement ED004.
7. Verify missing `.env` produces exactly one warning.
8. Verify multiple missing keys produce one aggregated warning.
9. Verify matching keys.
10. Verify CRLF.
11. Verify comments.
12. Verify `export` syntax.
13. Verify duplicate keys.
14. Verify unsupported syntax handling.
15. Verify secret sentinel non-disclosure.
16. Verify no values enter findings.
17. Verify no values enter terminal or JSON output.
18. Run the complete test suite.

### Constraints

- Never retain dotenv values.
- Never print complete dotenv lines.
- Never expose secrets in exception messages.
- Never automatically create `.env`.
- Never claim template variables are necessarily required.

### Completion

Report actual results and STOP.

---

## MILESTONE 6 — ED005: Requested Script Availability

### Objective

Implement conservative npm script-declaration checks and the explicitly modeled special cases.

### Before Implementation

STOP and present:

- npm behavior assumptions.
- Which assumptions are verified from documentation.
- Which assumptions are marked `needs checking`.
- Expected classifications.
- Fixture plan.
- Test plan.
- Exact commands to run.

Wait for approval.

### Required Sequence

1. Review the npm documentation references in this specification.
2. Create `ed005-missing-script`.
3. Create `ed005-start-fallback`.
4. Create `ed005-restart-fallback`.
5. Write failing ED005 tests.
6. Demonstrate the intended failure.
7. Implement ordinary script lookup.
8. Implement conservative `start` fallback behavior.
9. Implement conservative `restart` handling.
10. Implement conservative `stop` handling.
11. Implement declared/missing `test` behavior.
12. Implement documented `env` handling.
13. Verify pre/post hooks do not substitute for a missing script.
14. Verify missing `start` and missing `server.js` produce `error`.
15. Verify missing `test` produces `error`.
16. Verify unverified npm behavior produces `unknown`.
17. Verify no scripts are executed.
18. Verify no script command bodies are interpreted.
19. Run the complete test suite.

### Constraints

- No npm execution.
- No subprocesses.
- No execution or import of `server.js`.
- No automatic fixes.
- No unsupported claims about npm behavior.

### Completion

Report actual results and STOP.

---

## MILESTONE 7 — CLI Reporting and Final Verification

### Objective

Complete and verify the human-readable CLI, JSON output, documentation, and end-to-end safety guarantees.

### Before Implementation

STOP and present:

- Final reporting design.
- Exit-code validation plan.
- JSON contract tests.
- Read-only verification plan.
- Compatibility testing plan.
- Documentation changes.
- Exact commands to run.

Wait for approval.

### Required Sequence

1. Complete the human-readable terminal reporter.
2. Complete the JSON reporter.
3. Enforce deterministic finding order.
4. Enforce stable source-file paths.
5. Implement final summary counts.
6. Implement final exit-code behavior.
7. Validate JSON output for successful scans.
8. Validate JSON output for confirmed errors.
9. Validate JSON output for handled CLI failures.
10. Ensure stdout contains only JSON in JSON mode.
11. Verify PASS/SKIP statuses are not serialized as findings.
12. Verify warning and unknown classifications.
13. Verify file non-modification.
14. Verify secret-value non-disclosure.
15. Verify no network operations.
16. Verify no project script execution.
17. Verify no subprocess-based diagnostics.
18. Run all fixture tests.
19. Run all CLI integration tests.
20. Run all read-only tests.
21. Test the minimum documented Node.js runtime when available.
22. Test a currently supported Node.js LTS runtime when available.
23. Update README documentation.
24. Review all changed files.
25. Run the complete test suite.

### Completion

Report:

1. Files changed.
2. Total tests.
3. Passed tests.
4. Failed tests.
5. Skipped tests.
6. Compatibility environments tested.
7. Unverified compatibility claims.
8. Confirmed safety properties.
9. Remaining limitations.
10. Git status.

STOP.

---

## FINAL ACCEPTANCE GATE

The project must not be declared complete unless:

- All seven milestones have been approved and completed.
- All five diagnostic rules are implemented.
- Every rule was developed fixture-first and test-first.
- Every rule has automated tests.
- ED002 supports all required SemVer forms.
- Unsupported ED002 syntax returns unknown.
- ED003 correctly identifies supported package-manager conflicts.
- ED004 never exposes environment values.
- ED004 emits one warning when `.env` is absent.
- ED005 follows the specified conservative npm behavior.
- ED005 missing-start-without-fallback test returns error.
- ED005 missing-test test returns error.
- npm assumptions that remain unverified are labeled `needs checking`.
- JSON output follows the versioned contract.
- Human-readable output is accurate.
- Exit codes are correct.
- The CLI runs without a build step.
- No unapproved dependencies were introduced.
- No inspected files were modified.
- No fixture scripts were executed.
- No network requests were made.
- No unsupported features were added.
- All testing claims correspond to tests actually executed.

## FINAL AGENT INSTRUCTION

Begin by reading this entire `SPEC.md`.

Then present the **Milestone 1 implementation plan only**.

Include:

- Files you intend to create.
- Proposed interfaces.
- Read-only safety design.
- Tests you intend to write.
- Exact commands you intend to run.
- Any assumptions requiring approval.

**Do not create, edit, or delete files until I explicitly approve Milestone 1.**

**Do not implement multiple milestones together.**

**After each milestone, report results and stop for approval.**