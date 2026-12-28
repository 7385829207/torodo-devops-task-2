# Torodo DevOps Internship – Task 2
## Reproducible Release Build
# kathavan-api

Catalogue API and web player shell for the Kathavan audio app.
Kathavan Audio Pvt Ltd is a fictional company created for a Torodo internship task.

Standard library only. Python 3.9 or newer.

## Run locally

```
cd src
python -m kathavan_api
```

Then open http://127.0.0.1:8000/ and http://127.0.0.1:8000/healthz

## Run the tests

```
python -m unittest discover -s tests -v
```

## Build the release artefact

```
python build.py
```

The artefact is written to `dist/kathavan-api-<version>.tar.gz`.

## Tools

- `tools/inspect_artifact.py` lists what is inside an artefact, compares two artefacts,
  or compares an artefact with a list of file hashes from a server.
- `tools/verify_repro.py` builds the artefact twice in two different folders and
  reports every difference between the two results.
- `tools/hash_dist.py` prints the SHA-256 of the artefact in `dist/` (used by CI).
# Torodo DevOps Internship – Task 2
## Reproducible Release Build

### 1. Production Artifact Identification

Upload 2 (CI build) is the artifact deployed to production.

Evidence: Compared both uploaded artifacts against the SHA-256
checksums from prod-api-01.

- Upload 1 matching files: 3
- Upload 2 matching files: 31

Therefore, Upload 2 matches the production release.

### 2. Artifact Differences

The two uploaded archives differed in gzip timestamps,
file ordering, file metadata, file contents, and build metadata.

Upload 1 also contained local-overrides.json and a test
Python cache file that were absent from Upload 2.

### 3. Initial Build Test

Two initial builds generated different SHA-256 fingerprints.
This demonstrated that the original build was not reproducible.

### 4. Changes Made

- Fixed build metadata values.
- Sorted files before creating the manifest.
- Set gzip timestamp to zero.
- Set tar archive timestamps to zero.
- Normalized file permissions, UID, GID, username and group name.
- Sorted archive members before packaging.

### 5. Final Build Verification

Both consecutive builds generated the same SHA-256:

cc9c8741cd9b02dc9810bb44dd1c7d0cd013c25f956e10188abd4f04071595d1

Result: PASS – Reproducible build verified.

### 6. Explanation

Upload 2 is the production artifact because 31 file hashes
matched the production checksum evidence, compared with only
3 matches for Upload 1. Reproducible builds are important
because the same source code should generate exactly the same
release artifact every time. The original build included
variable timestamps, build IDs and environment metadata.
Archive member order and file metadata also caused differences.
I fixed these issues by normalizing metadata and sorting files.
I also set gzip and tar timestamps to fixed values.
After these changes, two consecutive builds produced identical
SHA-256 fingerprints. This confirms that the build is reproducible
in the tested environment.