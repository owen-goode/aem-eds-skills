---
name: assess-client-codebase
description: Use when the user wants to assess, review, or score a client's codebase against the aims in their client profile report, general code quality, and Edge Delivery Services (EDS) migration compliance — reads reports/<client>/client-profile.md, scans the code against this project's coding-standards and eds documentation, and writes a codebase assessment.
---

# Assess a Client Codebase (Aims, Code Quality, EDS Compliance)

Score a client's codebase on three dimensions and write one report:

1. **Aims alignment**: does the code help or hinder what the client said they want, as recorded in `reports/<client>/client-profile.md`?
2. **Code quality**: does the code meet the standards documented in `coding-standards/`?
3. **EDS migration compliance**: is the code ready for EDS (source AEM project), or does it follow EDS conventions (EDS repository)? Measured against `eds/`.

This skill complements `aem-client-discovery` (produces the profile) and `assess-aem-apis` (produces the API inventory). It reuses both rather than repeating them.

## Ground rules

- **Evidence only.** Every finding needs a file path and line number you have read. A grep hit is a lead, not a finding: open the file and confirm before recording it. Never infer client facts that are not in the profile.
- **Cite the standard.** Each finding names the project document it comes from (for example `coding-standards/SECURITY.md` §4). If no project document supports a check, do not rate it. Record it under "Observations (no project standard)".
- **Say what code cannot show.** Aims such as "time-to-publish under 5 minutes" or "no loss of SEO ranking" cannot be proved from source. Mark them `Not assessable from code` and say what evidence is needed.
- **Scope every search.** Follow Step 0 of `.bob/skills/assess-aem-apis/SKILL.md`: discover modules from the root `pom.xml`, search only source directories, and always exclude `target/`, `node_modules/`, `dist/`, `build/`, `.git/`, `*.min.js`, generated clientlib output, and `src/test`.
- **Coding standards target AEM 6.5 LTS.** `coding-standards/INDEX.md` says they are mostly applicable to AEM as a Cloud Service. When the profile says AEMaaCS, note that in the report and do not rate a finding that depends on a 6.5-only behaviour.
- Use `grep` with a narrow `path` and `include`, and `FindReferencingSymbols` to trace a flagged service to its callers.

## Step 1: Pick the client and the codebase

1. List `reports/*/client-profile.md` with `glob`. If the user did not name a client, use `ask_followup_question` with the clients found as suggested answers.
2. Read the chosen profile in full. If it does not exist, stop and offer to run `aem-client-discovery` first. Do not assess without aims.
3. Confirm the codebase path with the user (default: the current workspace root, or a path they give). Check that it is not this documentation repository.
4. **Detect the mode** by looking at the codebase root:
   - **Mode A, AEM source project** (migration readiness): root `pom.xml` with modules such as `core`, `ui.apps`, `ui.config`, `dispatcher`.
   - **Mode B, EDS repository** (migration compliance): `fstab.yaml` or `scripts/scripts.js` plus a `blocks/` directory, and no `ui.apps`.
   - Both present, or neither: ask the user which to assess. A mixed repository can be assessed twice and reported in two sections.
5. Output path: `reports/<client-slug>/codebase-assessment.md`, where `<client-slug>` is the directory that holds the profile. If the file exists, ask whether to overwrite or write a dated copy.

## Step 2: Build the Aims Register

Extract the client's aims from the profile into a numbered register (A1, A2, ...). Record each aim's exact wording and the profile section it came from.

| Profile section | Becomes |
|---|---|
| Business Context: reason for EDS, timeline and hard deadline, budget and capacity | Drivers and hard constraints |
| Migration Approach and Success Criteria: success criteria, phasing and pilot, content to retire, known blockers | Success criteria and scope |
| Delivery, Security, and Compliance: URL preservation, SEO, authentication, WCAG/GDPR | Mandatory requirements |
| Front-end and Design: performance baseline and target, browser support | Measurable targets |
| Integrations and Dynamic Features: servlets, secrets, third parties | Risk areas to verify in code |
| EDS Fit Observations (High and Medium) and Open Questions | Claims to confirm or refute from code |

Classify each aim:

- **Hard constraint**: deadline, "URLs must be preserved", compliance, anything the profile calls mandatory or critical.
- **Target**: measurable (Lighthouse 90+, 5 minute publish).
- **Preference**: stated wish (authoring experience, pilot site).

Fields recorded as `Unknown` in the profile are not aims. List them under "Profile gaps" and use code evidence to answer them where possible, such as the number of custom components or whether Experience Fragments are used.

Show the register to the user in chat before scanning and let them correct it.

## Step 3: Gather API and integration evidence (Mode A only)

1. Look for an existing `reports/*/aem-api-assessment.md` for this project. Read it, check that its date and project name match the codebase, and reuse its tiers and EDS Readiness Rating.
2. If none exists or it is stale, activate `assess-aem-apis` with `use_skill` and run it. It writes to `reports/<project-name>/aem-api-assessment.md`, which can differ from the client slug. Say so in the report and link to it.
3. Do not repeat its scans. Take from it: Tier 1 to 5 findings, the dispatcher proxy statuses, the component inventory, and the provisional flags.

## Step 4: Assess code quality

Run only the checks that apply to the files present. For each hit, read the file, then record severity, location, and the standard it breaches. Report counts per check, including zero ("0 uses of `getAdministrativeResourceResolver`").

Severity: **Blocker** (security or data exposure, or breaks production behaviour), **Major** (breaches a mandatory rule in the standards), **Minor** (convention or maintainability).

### Mode A: AEM source project

| Check | Search | Severity | Standard |
|---|---|---|---|
| Administrative session | `getAdministrativeResourceResolver`, `loginAdministrative` in `*/src/main/java` | Blocker | `coding-standards/JAVA-PATTERNS.md` §2.3, `SECURITY.md` §3 |
| Secrets in configuration | In `ui.config/src`, keys matching `password\|secret\|api[._-]?key\|token\|clientSecret` with a literal value | Blocker | `SECURITY.md` §4 |
| Sensitive paths exposed | `dispatcher/src` filters that allow `/system/console`, `/crx`, `/admin`, `/bin/querybuilder.json`, `/etc/cloudservices`, `/apps`, `/libs`, or `/bin/*` globally | Blocker (Major for `/bin/*`) | `SECURITY.md` §6, `JAVA-PATTERNS.md` §4.2 |
| Unsafe HTL contexts | `context='unsafe'`, `context="unsafe"`, and `context='html'` in `ui.apps/src/**/*.html`. Check whether the value is user-supplied or sanitised | Blocker if user content, otherwise Major | `FRONTEND-STANDARDS.md` §1.4, `SECURITY.md` §1 |
| Referrer filter | `allow.empty` set to `true` in the Sling Referrer Filter config | Major | `SECURITY.md` §2.1 |
| Java-generated HTML without XSSAPI | Servlets or models that write markup to a response without `XSSAPI` | Major | `SECURITY.md` §1.3 |
| Deprecated OSGi annotations | `org.apache.felix.scr.annotations` | Major | `JAVA-PATTERNS.md` §1.1 |
| Resolver lifecycle | `getServiceResourceResolver` outside try-with-resources or `finally`; a `ResourceResolver` held in a field of an OSGi component | Major | `JAVA-PATTERNS.md` §3 |
| Unchecked `adaptTo` | `adaptTo(...)` chained to a method call with no null check | Major | `JAVA-PATTERNS.md` §5 |
| Queries in the render path | `QueryBuilder`, `createQuery`, SQL2 or XPath inside Sling Models reached from HTL via `data-sly-use` | Major | `OVERVIEW.md` §4.2 |
| Writes in the render path | `commit()` or `resolver.create` in a model or a `doGet` | Major | `CONTENT-REPOSITORY.md` §4.3 |
| JSP | `*.jsp` under `ui.apps` | Major | `FRONTEND-STANDARDS.md` §1 |
| Modifying `/libs` | Files under `ui.apps/**/jcr_root/libs/` | Major | `OVERVIEW.md` §1, §3.1 |
| Clientlib proxy | `cq:ClientLibraryFolder` under `/apps/` without `allowProxy` true | Major | `FRONTEND-STANDARDS.md` §3.1, §3.3 |
| Second jQuery copy | `jquery*.js` bundled in a project clientlib | Major | `FRONTEND-STANDARDS.md` §5.3 |
| Reindex left on | `reindex="{Boolean}true"` in an `oak:index` definition | Major | `CONTENT-REPOSITORY.md` §5.2 |
| Logging | `System.out`, `System.err`, `printStackTrace`, `java.util.logging` | Minor | `JAVA-PATTERNS.md` §6 |
| `@Inject` in Sling Models | `javax.inject.Inject` | Minor | `skills/CLOUD-SERVICE.md` (`code-assessment/inject-in-sling-model`) |
| Path-bound servlets | `@SlingServletPaths`, `paths =` | Minor | `JAVA-PATTERNS.md` §4.2 |
| Naming | Models not ending in `Model`, services without `Impl`, servlets without `Servlet`; uppercase or underscores in component node names | Minor | `JAVA-PATTERNS.md` §7, `CONTENT-REPOSITORY.md` §1.2 |
| Component definitions | Missing `jcr:title` or `componentGroup` in a `cq:Component` `.content.xml` | Minor | `FRONTEND-STANDARDS.md` §2 |
| Inline styles and `!important` | `style=` in HTL; `!important` in project CSS without a comment | Minor | `FRONTEND-STANDARDS.md` §4.2 |
| Template strategy | Count static templates versus editable templates; count templates against distinct page structures | Minor | `OVERVIEW.md` §2.1 |
| Error pages | No `sling/servlet/errorhandler` overlay under `ui.apps` | Minor | `OVERVIEW.md` §6, `SECURITY.md` §7 |

Also record, unrated, under "Observations (no project standard)": test presence (`src/test`), dependency versions in `pom.xml`, and anything else you noticed that no project document covers.

### Mode B: EDS repository

Apply `eds/BLOCKS-ARCHITECTURE.md`, `eds/OVERVIEW.md`, and `eds/FORMS.md`.

| Check | Search | Severity | Standard |
|---|---|---|---|
| Frameworks in blocks | `react`, `vue`, `angular`, `jquery` imports in `blocks/`, `scripts/` | Major | `BLOCKS-ARCHITECTURE.md` §5 |
| Build step at runtime | `webpack`, `vite`, `rollup`, `parcel` producing the code that is served | Major | `OVERVIEW.md` §3 |
| Third parties outside the delayed phase | Analytics, tag manager, consent, chat, or tracking script URLs in `head.html`, `loadEager`, or `loadLazy` | Major | `BLOCKS-ARCHITECTURE.md` §2 |
| Block structure | Each `blocks/<name>/` has `<name>.js` and `<name>.css`; the JS has a default-exported `decorate(block)` | Major | `BLOCKS-ARCHITECTURE.md` §1, §3 |
| Block CSS isolation | Block CSS selectors not scoped to the block class | Minor | `OVERVIEW.md` §3 |
| LCP handling | `loading="lazy"` on the first image; heavy work in the hero block; no `fetchpriority` | Major | `BLOCKS-ARCHITECTURE.md` §2, `TROUBLESHOOTING.md` §5 |
| Heavy libraries | Large third-party libraries imported statically instead of with `await import()` | Minor | `BLOCKS-ARCHITECTURE.md` §5 |
| Secrets in client code | API keys, tokens, or client secrets in `blocks/` or `scripts/` | Blocker | `eds/AUTH.md` §2, `assess-aem-apis` Tier 5 |
| Form submission | A `form` block that posts files as JSON; submission URL without CORS support | Major | `FORMS.md` §4, §5 |

Record the state of the root configuration files named in `eds/MOUNTPOINTS-CONFIG.md` §1 (`fstab.yaml`, `helix-query.yaml`, `helix-sitemap.yaml`). `redirects.xlsx` and `headers.xlsx` live in the content source and cannot be verified from code, so list them under "Needs confirmation".

## Step 5: Assess EDS migration compliance

### Mode A: readiness

Using the Step 3 evidence and the checks below, record each item as **Ready**, **Needs rework**, **Blocked**, or **Needs confirmation**, with the EDS pattern from the project docs.

| Area | What to establish from code | EDS pattern and source |
|---|---|---|
| Components | Count of custom components, and which carry a backend dependency (from the `assess-aem-apis` component inventory) | One block each: `eds/BLOCKS-ARCHITECTURE.md` |
| Server-side logic | Tier 1, 2, 3, and 5 findings from `assess-aem-apis` | Block JavaScript, App Builder, Edge Worker, or API Mesh |
| Redirects | Rewrite maps and redirect rules in `dispatcher/src`: count the rules | `redirects.xlsx`: `eds/MOUNTPOINTS-CONFIG.md` §3 |
| Response headers | CSP, CORS, and cache headers set in dispatcher or filters | `headers.xlsx`: `eds/MOUNTPOINTS-CONFIG.md` §4 |
| Protected content | CUGs, `granite:AuthenticationRequired`, auth filters, permission-sensitive caching | Edge authentication: `eds/AUTH.md` §4 |
| Forms | `form` component use and servlet-backed submission | Spreadsheet forms: `eds/FORMS.md` |
| Search and listing | Search servlets, QueryBuilder, `list` and `search` components | Query index: `eds/QUERY-INDEX.md` |
| Fragments | Experience Fragment and Content Fragment use, JSON consumers | Nav and footer documents, fragments |
| Third-party tags | Tag and consent scripts loaded in `ui.apps` HTL or clientlibs | Delayed phase: `eds/BLOCKS-ARCHITECTURE.md` §2 |
| Authoring | Editable templates, policies, dialogs | Universal Editor or document authoring: `eds/UNIVERSAL-EDITOR.md` |

### Mode B: compliance

Report the Mode B code quality results as the compliance result, and add:

- Whether the code follows the repository layout in `eds/MOUNTPOINTS-CONFIG.md` §1.
- Whether every server-side dependency identified in the profile (servlets, proxies, secrets) has a replacement in the repository or is listed as outstanding.
- Items that need the live site or content source to verify: redirects, headers, Admin API status (`eds/ADMIN-API.md`), Core Web Vitals.

## Step 6: Score each aim

For every aim in the register, set a verdict using the evidence from Steps 3 to 5:

| Verdict | Meaning |
|---|---|
| **Supported** | The code shows no obstacle and, where relevant, the needed pieces exist |
| **At risk** | Code evidence makes the aim harder, but a workable path exists |
| **Blocked** | Code evidence makes the aim unachievable without a decision or new work |
| **Not assessable from code** | Needs measurement, content, or a person to confirm. Say which |

Link each verdict to its evidence (finding IDs and file paths). Where the profile has a High complexity fit observation, state whether the code confirms, refutes, or enlarges it. Where code shows something the profile does not mention, add it as a new risk. A hard constraint with a Blocked verdict makes the Aims rating Red.

## Step 7: Rate and write the report

Rate each dimension:

| Dimension | Green | Amber | Red |
|---|---|---|---|
| Aims alignment | No hard constraint is At risk or Blocked | A hard constraint is At risk, or a target is Blocked | A hard constraint is Blocked |
| Code quality | No Blocker, and at most a few Major | Several Major, no Blocker | Any Blocker |
| EDS compliance | Mode A: `assess-aem-apis` rating High, no Blocked items. Mode B: no Blocker or Major | Mode A: rating Medium, or Needs rework items only. Mode B: Major only | Mode A: rating Low, or any Blocked item. Mode B: any Blocker |

Mark a rating **provisional** when the `assess-aem-apis` rating is provisional, when conditional dispatcher rules are unresolved, or when product-supplied code could not be read. The overall rating is the worst of the three. State the criteria that produced each.

Resolve the date with `date -u +%Y-%m-%d` and write the file with `write_file` (do not use a shell heredoc). Use this structure:

```markdown
# Codebase Assessment: <Client name> — <Project name>

**Client profile:** reports/<slug>/client-profile.md (last updated <date>)
**Codebase:** <path>, mode <A: AEM source | B: EDS repository>
**Date:** <UTC date>
**API assessment used:** <path and date, or "not applicable">

## 1. Executive Summary
Overall rating and one line per dimension (rating, provisional flag, deciding criterion).
Top 5 risks to the client's aims, each with finding IDs.

## 2. Aims Register and Verdicts
| ID | Aim (client wording) | Type | Verdict | Evidence | What would change the verdict |

## 3. Code Quality Findings
Counts per check (including zero), then a table:
| ID | Severity | Location (file:line) | Finding | Standard | Related aims |

## 4. EDS Compliance
Mode A: readiness table from Step 5. Mode B: compliance results.

## 5. Scan Coverage
Modules scanned and not present, excluded paths, unverified items (environment values, product-supplied code, conditional rules), checks skipped because a module was absent, AEMaaCS versus 6.5 caveats.

## 6. Profile Gaps and Open Questions
Profile `Unknown` fields the code answered, those it did not, and new questions raised by the code.

## 7. Observations (no project standard)
Unrated notes.

## 8. Recommended Actions
Ordered by effect on the aims, each tied to finding IDs and aims. Effort as S, M, or L only when the profile or code gives a basis; otherwise leave it out.
```

## Step 8: Wrap up

1. Tell the user the full report path, the overall rating, and the three dimension ratings with their provisional flags.
2. List the aims marked Not assessable from code and what is needed to settle each.
3. Suggest follow-ups, using only skills that exist. `aem-client-discovery` (update the profile with the gaps found). If the plugin skills catalogued in `skills/EDS-DEVELOPMENT.md` and `skills/EDS-CONTENT-OPS.md` are installed, `code-review`, `building-blocks`, `cwv-optimizer`, `accessibility-fix`, and `content-audit` are relevant. Check they are available before naming them.
4. Do not add the report to git or edit `.gitignore` unless the user asks. Mention that `reports/` will show as untracked in a git workspace.
