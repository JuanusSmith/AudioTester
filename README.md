# AudioTester

AudioTester is a small Windows tool that checks **MP3, Ogg Vorbis, FLAC and WavPack** files for errors: corrupt data, truncated files, lost sync and failed CRC or MD5 checks. Drop files or folders onto the window and it tests them in parallel, one worker thread per logical processor, then lists every file that failed (with the reason) and every file that passed.

AudioTester was written by **James Chapman** ([vuplayer.com](http://www.vuplayer.com)) and released under the MIT license. Version 1.7 came out in 2015. This repository is an **unofficial update of 1.7** with bug fixes, current codec libraries and a Visual Studio 2026 build. All credit for the original program goes to James Chapman. His original readme is included unchanged as [ORIGINAL_README.txt](ORIGINAL_README.txt).

## Usage

- Drop files or folders onto the window. Folders are scanned recursively.
- Or start it from the command line with one or more files or folders:

  ```
  AudioTester.exe "D:\Music\Album 1" "D:\Music\track.flac"
  ```

  If AudioTester is already open, a new launch hands its files to the open window.
- Press **Stop** to cancel the files still waiting in the queue.
- Select the results with **Ctrl+A** and copy them with **Ctrl+C**.
- The system menu (click the window icon) has **About AudioTester**, which shows the codec library versions.

## What changed in 1.7.3 (2026)

- **Results replaced or split:** the app took "all threads idle" to mean a scan was done, but a thread could wake late, or go idle just before more files were added. Results could then be overwritten by `0 files scanned`, or shown as several partial summaries with counts like `[1/0]`. It now counts the results of the files added.
- **Second launch with several files:** they were handed over one at a time, so if a small file finished before the next one arrived, its result was replaced. They are now sent together and scanned as one batch.
- **Lost results:** results were sent as window messages, which Windows drops once 10,000 are waiting. They now go through a queue.
- **DSD WavPack:** valid `.wv` files holding DSD audio were reported as `UNABLE TO OPEN DECODER`.
- **Lyrics3v1 MP3 tags:** a valid tag was usually reported as `BAD LYRICS3v1 TAG` when the audio before it contained a zero byte.
- **Truncated FLAC:** a file with no stored length that ended inside its metadata or one byte into a frame header passed. A file cut exactly between frames was reported as `MD5_MISMATCH` instead of `TRUNCATED`.
- **MP3 error times:** `LOST SYNC` times included any false frame headers found while re-syncing.
- **Results list:** two failed files whose names Explorer sorts as equal are both listed.
- **Folder scan:** only junctions and symlinks are skipped, not every reparse point (such as OneDrive folders).
- **Tests:** 6 more test files covering these fixes (35 in total), and the GUI test checks that a second launch forwards several files as one batch.
- **Build:** GitHub Actions builds the x64 and Win32 exes with Visual Studio 2026, tests them and packages them for release.

## What changed in 1.7.2 (2026)

- **All processors used:** one worker thread per logical processor, across all processor groups, instead of at most 16. With more than 16 threads, a single shared progress bar shows overall progress instead of one bar per thread.
- **Per-monitor DPI:** the window rescales its font and layout when moved to a monitor with a different display scale (Windows 10 1703 or later; older Windows falls back to system DPI).
- **Free-format MP3:** files with a free-format bitrate (bitrate index 0) are now checked like any other MP3 instead of being reported as `UNRECOGNISED FORMAT`. The frame length is found from the distance to the next frame header, and every later frame is checked against it. An invalid bitrate index (15) is now rejected; before, it produced a 1-byte frame.
- **Closing mid-scan:** result text that worker threads had already sent, but the window hadn't shown yet, was leaked. It is now freed.
- **Version info:** the exe's Properties > Details tab now shows version 1.7.2 and marks it as an unofficial build. In 1.7.1 it still said 1.7.
- **Build:** no compiler warnings at /W4. `/analyze` reports only uninitialized-member warnings (C26495) on decoder members that are used only after a file opens successfully.
- **Tests:** a free-format MP3 and three damaged copies of it (29 test files in total), and the GUI test also checks per-monitor DPI awareness.

## What changed in 1.7.1 (2026)

### Bug fixes

| Area | Problem in 1.7 | Fix |
|---|---|---|
| FLAC | Valid files whose STREAMINFO block stores a total sample count of 0 ("unknown", common with streamed or piped encodes) were failed with `EXTRA SAMPLES`. | The sample-count check is skipped when the total is unknown. |
| FLAC | An empty or non-FLAC `.flac` file was reported as `MD5_MISMATCH`. | Reported as `NO FLAC STREAM FOUND`. |
| MP3 | The ID3v2 header was read as signed `char`, so the tag-size checks never worked and size bytes ≥ 0x80 produced a wrong size. | Read as `unsigned char`, so malformed tags are reported as `BAD ID3v2 TAG`. |
| MP3 | Re-syncing after an error called itself recursively, up to about 65,000 levels deep on junk data (stack overflow risk). | Rewritten as a loop. |
| Ogg, FLAC, WavPack | Some decoder errors returned failure without setting the error text, so garbage memory was displayed. | Error buffers are initialised, and unknown error codes are reported by number. |
| WavPack | A file that couldn't be opened crashed the app (`fread` on a null file handle). | Reported as a failure instead. |
| Network paths | Every path got a `\\?\` prefix, which breaks `\\server\share` paths: **a network folder found 0 files.** Relative command-line paths broke the same way. | Paths are resolved to full paths first, and UNC paths use the correct `\\?\UNC\` form. |
| Single instance | A second launch exited without passing on its files, and only the first command-line argument was used. | All arguments are used, and a second launch forwards its files to the open window. |
| Queue | A race in the work queue could leave newly added files waiting until the next drop. | The "files pending" event is reset while the queue lock is held. |
| Results order | Results were sorted by raw character codes, so lowercase names (e.g. `blink-182`) came after all uppercase ones, and track 10 came before track 2. | Sorted the way Explorer does: case-insensitive, with numbers in numeric order. |
| Large files | File sizes and positions were 32-bit, so files over 2 GB failed. | 64-bit throughout (the Vorbis library's own tell callback is still 32-bit). |
| Folder scan | Skipped any folder starting with `.`, and followed junctions and symlinks (possible endless loop). | Skips only `.` and `..`, and does not follow junctions or symlinks. |
| 64-bit build | `%d` was used to print `size_t` values (undefined behaviour on x64). | Uses `%zu`. |

### Performance and UI

- Choosing a decoder no longer holds the queue lock, so adding files or pressing Stop doesn't wait behind a big file load. Whole-file loads into memory still happen one at a time, as the original intended, to avoid disk thrashing, but they now have their own lock.
- In-memory loading is capped at 256 MB per file. Larger files are read with a buffered stream, which keeps memory use reasonable with many threads.
- Worker threads are no longer pinned to specific CPU cores, which works poorly on modern CPUs with mixed performance and efficiency cores.
- The app is DPI-aware and uses the system UI font, so it is no longer tiny or blurry on high-resolution screens.
- The 32-bit build is large-address-aware.

### Libraries and build

- The codec libraries are updated from 2014 versions (several releases since then fixed security issues triggered by crafted files):

  | Library | 1.7 | 1.7.1 |
  |---|---|---|
  | libogg | 1.3.2 | 1.3.6 |
  | libvorbis | 1.3.4 | 1.3.7 |
  | libFLAC | 1.3.1 | 1.5.0 |
  | WavPack | 4.70 | 5.9.0 |

- The libraries come from [vcpkg](https://vcpkg.io), with versions pinned in `vcpkg.json` and `vcpkg-configuration.json`. They are linked statically, so the exe needs no DLLs.
- The project builds with Visual Studio 2026 (v145 toolset) at warning level 4, for both x64 and Win32.
- The About box reads library versions from the libraries at run time instead of hardcoding them.

## Tests

The `tests/` folder (added in 1.7.1) holds:

- **`make_test_files.cpp`**: writes known-good files for every format (FLAC with and without a stored length, Ogg Vorbis, WavPack with MD5 and with DSD audio, and MP3 with and without CRCs or an ID3v2 tag, and in free format).
- **`make_damaged_files.py`**: makes damaged copies (truncated, flipped bytes, a broken frame header, damaged CRC-protected data, a malformed ID3v2 tag, junk and empty files) and an `expected.txt` listing the right result for each file.
- **`decoder_test.cpp`**: runs each file through the same decoder loop as the app, in both in-memory and buffered read modes.
- **`gui_test.ps1`**: starts the real app window, reads its results and checks them against `expected.txt`. It also checks that the window is per-monitor DPI aware and that a second launch with relative paths forwards its files to the open window. Use `-Data` to point it at a network path.

All 35 test files give the expected result on both the x64 and Win32 builds. GitHub Actions builds both and runs these tests on every change to `main` (`.github/workflows/build.yml`). On the files from 1.7.1, the original 1.7 exe wrongly fails the valid FLAC with an unknown length, ignores the second launch, and finds no files at all on a network path.

## Building

See [BUILDING.txt](BUILDING.txt). In short: Visual Studio 2026 with the C++ desktop workload, then

```
vcpkg install --triplet x64-windows-static --x-install-root=vcpkg_installed\x64
vcpkg install --triplet x86-windows-static --x-install-root=vcpkg_installed\x86
msbuild AudioTester.vcxproj /p:Configuration=Release /p:Platform=x64
msbuild AudioTester.vcxproj /p:Configuration=Release /p:Platform=Win32
```

The output is `x64\Release\AudioTester.exe` and `Release\AudioTester.exe`. This repository contains source only, with no prebuilt exes.

## Known limitations

- MP3 checking is structural: frame sync, frame lengths, truncation, tags and (where present) frame CRCs. The audio itself is not decoded, so damage inside an MP3 without CRCs can go unnoticed.
- Ogg Opus, M4A/AAC/ALAC, WAV/AIFF and APE are not supported.
- Results can only be copied from the window, not saved to a file.

## Version history

**1.7.3** (unofficial, 24 December 2026): fixes for lost, split or overwritten results, DSD WavPack, Lyrics3v1 tags and truncated FLAC detection, as described above.

**1.7.2** (unofficial, 18 October 2026): uses all processors, per-monitor DPI, free-format MP3 support, a leak fix, corrected version info and a warning-free build, as described above.

**1.7.1** (unofficial, 17 October 2026): bug fixes, updated codec libraries, VS2026 build and tests, as described above.

Earlier versions (1.0 to 1.7, 2007 to 2015) are listed in [ORIGINAL_README.txt](ORIGINAL_README.txt).

## License

MIT. See [LICENSE](LICENSE). The original copyright belongs to James Chapman (2015).

The codec libraries the program links against are separate works under their own BSD-style licenses: libogg and libvorbis (Xiph.Org Foundation), libFLAC (Josh Coalson and Xiph.Org Foundation) and WavPack (Conifer Software). `md5.c` and `md5.h` are by L. Peter Deutsch (Aladdin Enterprises), under the zlib-style license in their headers.
