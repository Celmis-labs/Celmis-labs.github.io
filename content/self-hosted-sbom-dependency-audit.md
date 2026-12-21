Celmis generates a software bill of materials and runs a dependency and CVE audit across all connected repositories on your own server. The SBOM is CycloneDX 1.5 JSON, one document per repository, with a package URL for every component and the known vulnerabilities in the same file. The audit is deterministic: it uses each ecosystem's own auditor and OSV, and no language model decides what is vulnerable.

## What is exported

Two artefacts come out of every audit run. Neither needs a model key.

**The SBOM.** One CycloneDX document per repository. In it:

- `specVersion` is `1.5`, and the format is JSON;
- each component has a name, a version, a `purl`, and a scope of `required` or `optional` for development dependencies;
- each component records its ecosystem. How the version was known (`lock`, `pin`, `resolved` or `range`) is in the audit report, not yet in the SBOM. `range` means the version is the floor of a range, not what is installed;
- vulnerabilities sit in the same document, each with an id, a severity, a pointer to the affected component and, where one exists, a recommended version;
- the root component is the repository at the commit the audit read, and the serial number is derived from the repository and the commit. Two exports of the same commit are the same document.

A scan that found nothing still writes an empty `vulnerabilities` list and the property `celmis:vulnerability-scan` with the value `performed`. Without a scan the property says `not-performed`. A reader can tell "checked and clean" from "not checked".

**The evidence pack.** One archive per audit run:

```text
sbom/<repo>.cdx.json      CycloneDX, one per repository
findings.json             every vulnerability, with its severity and fix
timeline.jsonl            when each run happened and what it found
summary.md                a cover sheet for a human reader
MANIFEST.json             sha256 of every file above
```

## How the audit is run

Celmis reads manifests and lock files, so transitive dependencies are covered where a lock file exists. It then runs the native auditor where the tool is installed (`pip-audit`, `npm audit`, `govulncheck`, `cargo audit`) and OSV-Scanner everywhere else.

You can start a run in four ways:

- from the web app;
- a sentence in the box for work across repositories, such as "audit every repository under acme-ai". Celmis lists the repositories this resolves to and waits for a second press;
- the MCP tool `start_dep_audit`, which needs a write scope;
- the HTTP API, `POST /api/deps/audit`.

When the run is done, the SBOM is one request. With `?repo=` you get one repository as a file. Without it you get every repository in the run as a zip:

```text
GET /api/deps/{run_id}/sbom?repo=<slug>
GET /api/deps/{run_id}/evidence
```

Over MCP the read tools are `get_dep_audit`, `list_dep_findings`, which lists the worst first, `audit_delta` for what changed since the previous audit, and `export_sbom`.

A finding has a **Fix from here** button. It opens a session that already holds the repository, the package and both versions, and the result is a pull request. The page on [turning an alert into a pull request](/alert-to-pull-request/) describes that flow.

## A worked example: check a pack you did not produce

The evidence pack has a verifier that is a separate package, with no dependencies and no network calls. It runs on any Python from 3.9, on a machine that has never run Celmis:

```bash
pip install celmis
celmis verify evidence-pack.zip --manifest-sha256 <hex>
```

It recomputes every sha256 the manifest lists and reports three kinds of problem: listed but absent, mismatched, and present but unlisted. Exit code 0 means clean, 1 means problems were found.

The `--manifest-sha256` value needs a sentence. The digests in `MANIFEST.json` prove the archive is internally consistent. On their own they do not prove it is the archive that was exported, because the manifest holds no hash of itself, and whoever edits a file can rewrite its entry. So the export returns the manifest's own sha256 in a response header, `X-Celmis-Manifest-SHA256`. Publish that value somewhere the pack is not, such as the audit ticket. The recipient then checks against a number that did not travel with the file.

## What the audit says it could not check

An ecosystem nobody scanned reports zero vulnerabilities exactly like a clean one. So coverage is shown next to the findings: which auditor produced each result, and what went unchecked and why. A missing lock file is a typical reason, because the tree cannot be resolved without it.

The audit also has caps on lock files, manifests and entries, so that it ends. When a cap cuts a list, the run summary records `truncated` for that repository, and the exported audit report names that repository. The SBOM and the pack do not carry that flag yet.

Beside CVE scanning there are deterministic checks that read files and use no model, among them `install_script` for packages that run code at install time, `non_registry` for dependencies pulled from a git URL or a tarball, `suspect_name` for typosquats and `lock_drift` for a lock file that no longer matches its manifest.

## The EU Cyber Resilience Act

Our [page on the Cyber Resilience Act](/cra/) describes two dates in Regulation (EU) 2024/2847. Reporting of actively exploited vulnerabilities began on 11 September 2026, on a 24-hour clock for the early warning. The essential requirements apply from 11 December 2027, among them a machine-readable SBOM covering at least the top-level dependencies.

The point that page makes is practical. To report within 24 hours you must first know whether the component is in your product, in which service and at which version. An inventory and a timeline answer that question.

Celmis does not claim regulatory compliance on anyone's behalf, and the pack it generates says so. It produces artefacts. Whether a filing is adequate is a judgement about an organisation. That page is a description, not legal advice.

## What it does not do

- It does not export SPDX. The format is CycloneDX 1.5 JSON.
- It does not sign the pack. Authenticity rests on publishing the manifest hash by a separate route.
- It does not decide exploitability with a model. A model, if you give it a key, writes the summary only.
- It does not notify a regulator or file anything for you.
- It does not merge the fix. A person reviews and merges the pull request.
- It does not run as a hosted service. There is no cloud edition. The audit runs inside your own installation.

## FAQ

### Which SBOM format and version does Celmis produce?

CycloneDX, spec version 1.5, as JSON, one document per repository. Every component carries a package URL.

### Does the audit need a language model or an API key?

No. The SBOM and the evidence pack are produced without a model key. A model is optional and only writes the summary.

### Can someone outside our company verify the pack?

Yes, offline, with `pip install celmis` and `celmis verify`. For proof that the pack is the one you exported, give them the manifest hash by a separate route.

### Is the audit part of the free edition?

Yes. Dependency audit and SBOM are in the free edition for up to five people, and the [pricing page](/pricing/) lists what a licence adds.

Full details are in the [guide](/docs/guide/).
