# Large download integrity: fetch, verify, repair

Load when a corpus is measured in GB, when a transfer died mid-file, or when an archive must be
proved good before anyone relies on it. The signed-URL capture steps live in SKILL.md; this file
covers what happens after the first byte lands.

## 1. Land it on the data volume, and do not unextract the world

- Check the target volume before starting (`df -h <vol>`, then a real write test with `touch`). A
  multi-GB archive plus its extraction does not belong on the boot disk; extraction commonly costs
  four to five times the archive size.
- Confirm the volume is writable and large enough for archive **plus** extraction, not just the
  archive.
- Extract only the labelled subset a test needs. An 80-group archive with six files per group does
  not become usable by unpacking 374 GB; it becomes usable by unpacking one group.

## 2. Get the size from the server, not the page

- The page badge is usually GiB while the object is decimal bytes, so a "65.76 GB" label is a
  70.6 GB object. `Content-Range` from a one-byte ranged GET is the authority.
- `HEAD` against a signed URL returns 403 because the signature covers GET. Use
  `curl -r 0-0 -D - "$URL"`.

## 3. Fetch in fixed chunks, under one writer

- One long connection decays. Fetch fixed-size chunks, each on its own connection, verify the part
  against the exact expected length, then place it.
- Guard with a `mkdir` lock so a second instance refuses rather than interleaving. Log the pid.
- Killing "the" writer is not enough: a `while true; do curl ...; done` restart loop relaunches
  curl seconds later. Kill by pattern that matches the wrapper as well, then confirm the file size
  is stable across two checks about 15 s apart before resuming.

## 4. Append is unsafe; positional writes are safe

The failure to design out: measure the file size `S`, fetch range `S..E`, then `cat part >> file`.
If any other process added bytes between the measurement and the append, the chunk is placed late
and every byte after it is shifted. Length verification passes, because it checked the part and not
its position. The archive then looks complete and fails its CRC hours later.

- Sequential pull, one writer, no other process touching the file: append is fine.
- Resume or repair into an existing file, or any doubt about other writers: write at absolute
  offsets.

```python
fd = os.open(path, os.O_WRONLY)
os.pwrite(fd, data, offset)
os.close(fd)
```

## 5. Verify with the archive's own checksums, and localize damage cheaply

`unzip -t archive` is the arbiter. It reads every entry and checks each CRC. A clean exit is the
only result that means good.

When it fails, do not re-download blind. The central directory at the end of a zip is usually
intact even when the middle is destroyed, and Python's `zipfile` reads only that tail:

```python
info = sorted(zipfile.ZipFile(p).infolist(), key=lambda i: i.header_offset)
with open(p, "rb") as f:
    for i in info:
        f.seek(i.header_offset)
        if f.read(4) != b"PK\x03\x04":
            bad.append((i.header_offset, i.filename))
```

Missing local-header signatures cluster into contiguous byte runs, which turns "the file is bad"
into "this range is bad" and a 25 GB splice instead of a 133 GB re-pull.

**The entry unzip names is not the entry that broke.** Its `bad zipfile offset` line reports where
the header check failed, which is the entry *after* the damaged data, so the break begins at that
entry's predecessor. Splicing from the reported offset leaves the first broken entry's payload
untouched and the next test still fails on exactly one entry. Scan for the first entry whose own
header offset is missing and start there.

Verify a repaired entry without a full re-test:

```python
with open(p, "rb") as f:
    f.seek(i.header_offset + 30 + len(i.filename.encode()) + extra_len)
    payload = f.read(i.compress_size)
out = zlib.decompress(payload, -15)          # raw deflate, method 8
assert (zlib.crc32(out) & 0xffffffff) == i.CRC
```

## 6. Repair, then re-test, and know when to stop patching

- Splice the damaged run with ranged GETs written positionally, extending a little past the run
  into known-good bytes. Overwriting correct bytes with the same bytes from the same object is
  harmless and removes a boundary guess.
- Re-scan headers (expect zero missing), then run the full CRC test again. Header signatures
  returning is necessary, not sufficient: the payload can still be wrong.
- If a second full test fails after a clean splice, stop patching and re-pull from zero. Repeated
  repairs on an archive of unknown provenance produce a file nobody can defend.

## 7. Report throughput honestly

- `du` reports allocated blocks, not logical length. A growing file's allocation jumps in chunks,
  so a 60 s `du` sample reads as a multi-GB/s burst that never happened. Sum `stat -f%z` deltas
  over at least 180 s.
- Two writers on one external rotating disk collapse to a crawl, and the disk is the bottleneck, not
  the network: a local copy measured 3.5 MB/s while two HTTP pulls were writing the same volume.
  Sequence disk-heavy verification against downloads, or say both are slowed.
- Quote the pessimistic estimate and what changes it. "About 2 hours, and it drops to one hour once
  the other pull finishes" is honest; a single point estimate off a short sample is not.

## 8. Check access before promising a corpus

A licence on the paper says nothing about whether the data is downloadable. Establish access first,
then quote a size.

- **IEEE DataPort.** Open-access items expose a token endpoint
  (`/dataport/s3-download-url/<id>?key=<base64 of the bucket path>&redirect=1`) that resolves to a
  signed storage URL. Subscription items do not: their file anchor is `href="#"`, and clicking it
  opens a modal reading "Subscription Required ... Your Status: No active subscription found".
  A CC BY 4.0 paper with a subscription wall is normal there.
- **Authors' mirrors rot.** A GitHub repo whose only file is an "open access" pointer can hold a
  SharePoint/OneDrive folder link that 401s anonymously. Test it with a ranged GET before building
  a plan around it.
- **Science Data Bank.** The anonymous details API returns `canGetZip: false` and an empty
  `inpackage` file tree, so per-file selection needs an account. `details/<id>?version=<V>&mode=front`
  still yields `Content.size` and `Content.count` for sizing.
- **Hugging Face.** `/api/datasets/<id>/tree/main` returns exact per-file sizes, so you can choose
  three packs out of a 1 TB repo. `/datasets/<id>/resolve/main/<name>` is directly curl-able, with
  spaces as `%20`, and resumes with `-C -`. RAR members need `bsdtar`; 7z fails on RAR5 v6.

## 9. Never report a job you have not confirmed

A background launch that returned successfully is not evidence the process survived, and a
verification test you believe you started is not running. Before telling the user a job is under
way, confirm it: a fresh log line, or `pgrep -fl <pattern>`. Claiming a CRC test was running when it
was never launched is a false statement about the record, and it is the same class of error as
reporting a clean result you did not measure.
