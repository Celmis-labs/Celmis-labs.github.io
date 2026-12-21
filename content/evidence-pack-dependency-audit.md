A verifiable evidence pack for a dependency audit is an archive of the audit's results plus a manifest of sha256 hashes, checked by a tool the recipient runs themselves. Celmis exports one per audit run and publishes the verifier as a separate package with no dependencies. The hashes prove the archive is internally consistent. Proof that it is the archive you exported needs one more step, which this page walks through from both sides.

How the audit and the SBOM are produced is on the page about [self-hosted SBOM and dependency audit](/self-hosted-sbom-dependency-audit/). This page is about handing the result to somebody who does not trust you yet.

## What is in the pack

| File | Content |
|---|---|
| `sbom/<repo>.cdx.json` | One CycloneDX 1.5 inventory per repository |
| `findings.json` | Every vulnerability, with severity and fixed version |
| `timeline.jsonl` | When each audit run happened and what it found |
| `summary.md` | The cover sheet for a human reader |
| `MANIFEST.json` | A sha256 for every file above |

The manifest also carries `product`, `generated_at`, `run_id`, `algorithm`, `files` and a format version.

Packs are built deterministically: fixed archive timestamps, sorted entries, sorted-key JSON. The same contents with the same timestamp produce identical bytes. Each export records the time it was made, so two exports of the same run have different manifest hashes. Publish the hash of the file you actually send.

## The sender's side: export and publish one number

Export the pack from a running installation:

```text
GET /api/deps/{run_id}/evidence
```

The response carries a header, `X-Celmis-Manifest-SHA256`. It is the sha256 of `MANIFEST.json` itself, and it is also written to the log.

Publish that value somewhere the pack is not: the audit ticket, a release note, the email that says the pack is coming. Do not put it only next to the zip. A hash that travels with the file it describes proves nothing.

## The recipient's side: verify offline

The verifier runs on any Python from 3.9, offline, on a machine that has never run Celmis:

```bash
pip install celmis
celmis verify --manifest-sha256 <hash> pack.zip
```

All the commands:

```text
celmis verify pack.zip            # exit 0 if intact, 1 if not, 2 on a usage error
celmis verify --manifest-sha256 HEX pack.zip   # closes the chain; see above
celmis verify --json pack.zip     # machine-readable, for a CI step
celmis show pack.zip              # print the manifest
celmis show --summary pack.zip    # print summary.md from inside the pack
celmis --version
```

`celmis verify` recomputes the sha256 of every file the manifest lists and reports three kinds of problem, one per line and by file name:

- a file listed in the manifest that is absent from the archive;
- a file whose recomputed sha256 does not match;
- a file present in the archive that the manifest does not vouch for.

The third matters as much as the second. An added file is content nobody signed.

Run without `--manifest-sha256`, the command prints the manifest's hash and says it checked internal consistency only.

## Exit codes, and why there are three

| Code | Meaning |
|---|---|
| 0 | Intact |
| 1 | Checked, and problems were found |
| 2 | Could not check |

The split between 1 and 2 is deliberate. Exit 1 says "I checked and it is wrong". Exit 2 says "I could not check". A file that cannot be opened is a 2, and so is an archive over the size limits. So is a `--manifest-sha256` value that is not 64 hex characters.

A hash that lost characters to a line wrap is a typing mistake. Reported as a mismatch, it would tell somebody their pack was altered.

A pack made by a newer Celmis than the verifier exits 1, but it is not reported as tampering. The manifest declares its format version, and the verifier answers "upgrade the verifier", not "this has been altered". Those are opposite answers, and the second is an accusation.

For a CI step, `--json` prints `ok`, `problems`, `files`, `run_id`, `generated_at`, `algorithm`, `manifest_version`, `manifest_sha256` and `manifest_sha256_checked`.

## The honest limit

`MANIFEST.json` records a hash for every other file and none for itself, because a file cannot contain its own hash. So `celmis verify` on its own catches a truncated download, a byte flipped in transit, and a file swapped or added by somebody who did not know the format.

It is not proof against forgery. Open the zip, edit a file, write its new sha256 into the manifest, repack: that passes. This was demonstrated against a real pack before the documentation was corrected. The edited archive verified as OK and exited 0.

The unforgeability lives in the second channel, not in the archive. With the manifest's hash from a route the sender of the file does not control, the manifest fixes every file and you fix the manifest. Without it, a green result means "consistent" and nothing more. The longer argument, in the context of the EU Cyber Resilience Act, is on [our page about the CRA](/cra/).

## Checking the checker

An auditor runs this tool on a laptop, on a file that arrived by email, from a party they are checking because they do not trust them.

- **No dependencies.** It uses only the Python standard library and opens no socket.
- **Size limits.** A zip declares each member's size before you read it. The verifier refuses an archive over 256 MiB, one member over 32 MiB, and more than 64 MiB uncompressed in total. A real pack is kilobytes. Members are hashed a megabyte at a time, and a stream that outgrows its own declared size is refused.
- **Its own hashes are published elsewhere.** Every published file's sha256 is recorded in `packaging/pypi/DIGESTS.md` in the git repository, not only on the package index that serves the files. That is the same argument the tool makes about a manifest, applied to itself.

You are also not required to use the tool. The manifest is plain JSON and sha256 is sha256.

## What it does not do

- It does not sign the pack. Authenticity rests on publishing the manifest hash by a separate route.
- It does not prove the audit was complete. Coverage, meaning which auditor produced each result and what went unchecked, is a property of the audit, described on the [SBOM page](/self-hosted-sbom-dependency-audit/).
- It does not state that any obligation is satisfied. A pack is a record of what an audit run found and when. It is not a compliance certificate, and Celmis does not claim regulatory compliance for anyone.
- It does not install the platform. `pip install celmis` gives you the verifier only.

## FAQ

### Does a green `celmis verify` mean the pack is genuine?

Only when you passed `--manifest-sha256` with a value obtained separately from the pack. Without it the result means the archive is internally consistent.

### Where does the manifest hash come from?

From the `X-Celmis-Manifest-SHA256` response header of the export, which is also logged. The sender publishes it where the pack is not.

### Is the evidence pack part of the free edition?

Yes. The dependency audit and its exports are in the free edition for up to five people, and they need no model key. Plans are on the [pricing page](/pricing/).

Installation of the platform is in the [guide](/docs/guide/#quick-start). More pages like this are under [guides](/guides/).
