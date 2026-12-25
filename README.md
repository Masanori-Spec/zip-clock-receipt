# ZipClockReceipt

[配布ZIPをダウンロード](./ZipClockReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


An offline, read-only before/after ZIP repacking receipt. It answers a narrow question that a normal archive listing cannot: **did unchanged files keep their recorded modification times, both for UTC-aware consumers and for consumers that only use the DOS wall-clock fields?**

A vendor can repackage an archive in another time zone. The file contents may be byte-identical, yet the central DOS display can change by hours while its UT timestamp still denotes the same instant. Conversely, removing UT can silently change the extraction time; two distinct instants can also collapse into the same two-second DOS value. Local file headers and the central directory can disagree. This tool separates those cases, preserving both observation paths and explicitly marking when it cannot establish a consistent UTC claim.

## Quick start

No installation, network or external dependencies for the app. Python 3.10+.

~~~sh
python zip_clock_receipt.py examples/rebase/before.zip examples/rebase/after.zip \
    --before-offset=+09:00 --after-offset=+00:00 \
    --receiver=+00:00 --receiver=+09:00 --receiver=-05:30 > receipt.json
~~~

The rebase case intentionally returns 2. It contains identical payloads, identical consistent UT instants, and changed DOS-only projections.

The producer offsets are **user assertions** about how each archived DOS wall clock was encoded; they do not alter UTC extended timestamps. The receiver offsets are hypothetical fixed local clocks, not inferred time zones. Supply one to twelve distinct offsets. Use the equals form for negative offsets. UTC is +00:00, Japan's fixed offset is +09:00. Use exactly the offsets applicable to the files in the comparison; if an archive spans DST changes, this bounded tool cannot encode that history in one offset.

Exit status:
- 0: no findings within this model. Every matched member has equal consistent UT metadata, equal reported timestamp representations and receiver epochs, with equal contents. Empty archives are also clean.
- 2: completed comparison with findings (including DOS-only/no consistent UTC, added/removed paths, metadata/payload/representation differences).
- 1: unsupported/malformed input or I/O error; no report. Argument-parser usage errors use 2 with stderr and no JSON.

The input archives are never modified or extracted by the app. Payload hashes are computed from bounded native ZIP streams, not from filenames/CRC alone. Reports go only to stdout; direct output to a new file if desired.

## Reading the receipt

Each member has:
- independent central/local header offsets; DOS wall string, DOS epoch under the **declared producer** offset; UT flags and signed seconds; central/local disagreement issues and unknown extra types;
- SHA-256 of the uncompressed content and length; paths are matched exactly, not by position;
- assurance: consistent_ut_metadata, dos_wall_only, or review. A consistent UT epoch requires both UT mtimes equal, flags/declaration consistency, identical DOS fields, no unknown extras and both producer-adjusted DOS differences at most one second. The one-second acceptance is an explicit conservative compatibility assumption for common upward/downward rounding of two-second DOS data, not a general statement about all ZIP writers. It does not prove original filesystem time or accuracy.
- per receiver four separate *models*: central DOS-only epoch, local DOS-only epoch, central UT-aware (UT mtime if present, otherwise that central DOS clock interpreted at receiver offset) and local UT-aware (likewise local). Unknown extra types withhold only that header's UT-aware projection; DOS-only is still an explicitly hypothetical raw DOS reading. Contradictory metadata may yield different model values, but the receipt never confers consistent UT assurance on that member.
- after-minus-before signed epoch deltas and source-switch flags for comparable paths. Unmodeled values do not become zero deltas.

The comparison distinguishes added/removed paths, payload changes, metadata review, consistent UT gained/lost/changed, absence of consistent UT, timestamp evidence changes (including a changed producer interpretation), and receiver epoch/source changes. Access/creation timestamps are displayed where defined in local UT and can trigger evidence change; it models only **mtime** consumption.

Seven included synthetic pairs with their real CLI reports:

| case | intended lesson |
|---|---|
| rebase | equal UTC mtimes but wall clocks changed; one odd-second writer rounds upward, the other down |
| lost | UTC precision/source lost while DOS wall stays unchanged |
| split | local/central UTC and DOS disagreements |
| unchanged | same timestamp evidence and payload despite compression change |
| membership | new/removed path and changed content |
| unknown | unknown extra type causes withholding |
| same_dos_different_ut | two exact UTC seconds share a central DOS wall |

## Supported subset and refusal

Single-disk ordinary contiguous ZIP (no self-extracting prefix, data descriptors, ZIP64, encryption, extra records, overlaps, padding or gaps), stored or deflated ordinary files, DOS/Unix made-by systems, safe ASCII relative paths with unique case-insensitive spelling, no directory entries, links or file/directory collisions. UTF-8 flag on ASCII is allowed. Maximum 32 MiB archive, 8 MiB expanded per member, 64 MiB expanded overall, 10,000 entries, 12 receiver offsets. ZIP EOCD comments are accepted only under the unambiguous bounded structure checked here. DOS calendar fields must be valid. The app checks local/central non-time fields, central-directory counts/offsets, native zipfile metadata, decompressed length and CRC, and computes SHA-256. It refuses malformed/duplicate extra fields and unsupported UT flags or lengths.

Supported extra-field timestamp syntax is Info-ZIP 0x5455: central flags refer to the local layout; central payload contains mtime only when flagged; signed 32-bit UTC seconds in documented order, local atime/ctime when flagged. The recognized v1 0x7875 UID/GID metadata is not used for timestamp interpretation or restored. Other well-framed extras (including NTFS, old Unix times, Unicode names, ZIP64 if encountered as a superfluous extra in otherwise ordinary structure) leave the relevant UT-aware model unavailable; full ZIP64 archives are refused. Unknown extras are not interpreted; non-ASCII paths are refused rather than decoded or rewritten. Duplicate member names are refused. No archive repair, timestamp writeback, filesystem extraction, permission restoration, encryption, DST/time-zone rule inference, NTFS subsecond precision, signature verification, Windows/macOS/Java/Go-specific extraction guarantees or general ZIP conformance claim.

## Concrete difference from existing behavior

PKWARE APPNOTE specifies DOS two-second timestamp fields; the Info-ZIP extra-field document adds UT UTC seconds and the asymmetric central/local payload shape. CPython exposes the central DOS tuple via ZipInfo.date_time, not an exact UTC timestamp. Info-ZIP's Unix extraction code reads local extended mtime first and otherwise converts local DOS time; its archive listing and extraction are therefore different observation routes. Existing zip, unzip, zipinfo and Python's native zipfile are valuable tools for one-file archive inventory/creation/extraction. ZipClockReceipt adds a two-archive, content-bound evidence comparison, explicit producer/receiver offsets, four observation models, consistency gates, exact source/epoch deltas and machine-readable review receipts. It is not a replacement archiver. Within the existing portfolio, NameQuay studies ZIP member name encoding, ArchiveBeacon Git archive behavior, TarTether TAR repeat path/hardlinks, FoldReceipt civil-time ambiguity; this deliberately restricts names and uses fixed offsets to focus on duplicated ZIP timestamp metadata. A public portfolio-repository keyword search for ZIP timestamp returned no match, not proof of global novelty.

Official sources and inspected implementation:
- PKWARE APPNOTE 6.3.11 preliminary, 4.3.7, 4.3.12, 4.3.16, 4.4.6: https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT
- Info-ZIP extrafld.txt, Extended Timestamp Extra Field and Info-ZIP New Unix Extra Field: https://sources.debian.org/src/unzip/6.0-29%2Bdeb13u1/proginfo/extrafld.txt
- Info-ZIP Unix get_extattribs and close_outfile: https://sources.debian.org/src/unzip/6.0-29%2Bdeb13u1/unix/unix.c/
- Info-ZIP check_for_newer (a separate update operation, not modeled as extraction): https://sources.debian.org/src/unzip/6.0-29%2Bdeb13u1/fileio.c/
- Python ZipInfo.date_time: https://docs.python.org/3/library/zipfile.html

Sources support the format and existing routes, not the claimed practical demand for this product. No market/customer validation.

## Reproduce verification

~~~sh
python -B tests/fixtures.py
python -B tests/oracle.py
python -B tests/guards.py
python -B tests/native_writer.py
~~~

Tests use only generated artificial data; native producer/extractor integration requires installed Info-ZIP zip and unzip at /usr/bin/zip and /usr/bin/unzip on Linux. These commands are not app dependencies. The oracle is a separately written ZIP byte encoder and calendar.timegm/source-fact model; not a round trip through the tool under test. It performs native zipfile reads and actual isolated unzip extraction under fixed POSIX TZ values, checking the extracted data and mtime down to integer-nanosecond representation. Separate real zip runs create archives from synthetic files with explicitly set mtimes, across producer offsets, with default and -X stripped extras. Tests never extract a user ZIP. Results recorded in verification/ (Python 3.12.16 and 3.13.5, Info-ZIP Zip 3.0 / UnZip 6.00 on Linux). Other OS/filesystem consumers and unsupported layouts remain untested.

MIT license; see LICENSE.
