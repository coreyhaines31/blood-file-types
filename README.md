# blood-file-types

Blood library and CLI that identifies a file from its leading bytes and extension and returns the MIME type.

Give it the first bytes of a file and, optionally, the file's name. It answers with a short type name (`png`), the MIME type (`image/png`), the canonical extension (`png`), and how it decided: `magic` (a byte signature matched), `extension` (only the name said), `both` (they agreed, or the name refined the signature, such as a ZIP named `.docx`), or `fallback` (no signature or known extension; the content looked like text, binary, or was empty).

It is a library other [Blood](https://github.com/anomalyco/blood) code imports (`filetypes`), plus a small command, `filetype`. There is no service, no account, no analytics, and no network access at runtime. It never executes input and never reads more than the first 64 KiB of a file.

> **Blood is pre-alpha.** The language and its standard library change between releases with no compatibility promise before 1.0. This project pins and was tested with **Blood 0.0.24**.

## Supported types

Run `filetype list` (or `filetype list --json`) for the full table with every extension. Types found by magic signature:

| Group | Types (short name) |
| --- | --- |
| Images | PNG (`png`), JPEG (`jpeg`), GIF (`gif`), WebP (`webp`), BMP (`bmp`), TIFF (`tiff`), ICO (`ico`), CUR (`cur`), AVIF (`avif`), HEIC/HEIF (`heic`), Photoshop (`psd`), SVG as text (`svg`) |
| Documents | PDF (`pdf`), RTF (`rtf`), Word (`docx`), Excel (`xlsx`), PowerPoint (`pptx`), OpenDocument text, spreadsheet and presentation (`odt`, `ods`, `odp`), EPUB (`epub`) |
| Archives | ZIP (`zip`), Java archive (`jar`), Android package (`apk`), gzip (`gzip`), bzip2 (`bzip2`), XZ (`xz`), Zstandard (`zstd`), tar, POSIX ustar or GNU (`tar`), 7z (`7z`), RAR 4 and 5 (`rar`) |
| Audio | MP3, from an ID3 tag or a layer III frame sync (`mp3`), AAC in ADTS (`aac`), WAV (`wav`), FLAC, also behind an ID3 tag (`flac`), Ogg (`ogg`), Opus (`opus`), M4A (`m4a`) |
| Video | MP4 (`mp4`), QuickTime MOV (`mov`), 3GP (`3gp`), WebM (`webm`), Matroska (`mkv`), AVI (`avi`), Ogg Theora (`ogv`) |
| Fonts | WOFF (`woff`), WOFF2 (`woff2`), TrueType (`ttf`), OpenType CFF (`otf`) |
| Programs and data | WebAssembly (`wasm`), ELF (`elf`), Mach-O (`macho`), Windows PE (`exe`), Java class (`class`), SQLite 3 (`sqlite`) |
| Markup | HTML (`html`), XML (`xml`) |

Found by extension only, since they have no signature: JSON, CSV, Markdown, CSS, JavaScript, YAML and TOML. When no signature and no known extension match, the answer is `text` (`text/plain`, valid UTF-8 without NUL bytes, or UTF-16 with a byte order mark), `binary` (`application/octet-stream`), or `empty` (`application/x-empty`, for zero bytes).

### How it decides

1. Empty input is `empty`, whatever its name.
2. A magic signature wins. If the extension names the same type, the method is `both`. If the extension names a type built on the detected one (a ZIP named `.docx`, an XML file named `.svg`), that type is used and the method is `both`. A disagreeing extension is ignored: a PNG named `photo.jpg` is `png` by `magic`.
3. Without a signature, a known extension decides (`extension`). Text content with a text-format extension, such as `data.json`, is `both`.
4. Otherwise the content check answers `text` or `binary` (`fallback`).

ZIP-based formats are told apart by walking the archive's first local file headers: the stored `mimetype` entry of EPUB and OpenDocument, the `word/`, `xl/` and `ppt/` folders of Office Open XML, `META-INF/MANIFEST.MF` for JAR, and `AndroidManifest.xml` or `classes.dex` for APK.

## Build

You need Blood 0.0.24 and Clang 16 or newer.

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"

git clone https://github.com/coreyhaines31/blood-file-types
cd blood-file-types
blood check
blood test
blood build filetype.main -o bin/filetype
sh tools/smoke.sh bin/filetype
```

`workspace.blood` pins `toolchain: "0.0.24"`. Newer Blood compilers switch to the pinned version, or refuse when it is too old unless you set `BLOOD_TOOLCHAIN`.

## CLI

```sh
filetype photo.jpg
# photo.jpg: image/jpeg (jpeg, .jpg, both)

filetype --json archive.bin
# [{"path":"archive.bin","name":"gzip","mime":"application/gzip","ext":"gz","method":"magic","bytes_read":8192}]

cat file | filetype -
# -: application/pdf (pdf, .pdf, magic)

cat data | filetype --name data.csv -
# -: text/csv (csv, .csv, both)

filetype list
filetype list --json
filetype --help
```

Pass several files to identify each. `-` reads stdin; `--name NAME` gives stdin a file name for the extension hint. To identify a file literally named `list`, write `filetype -- list` or `filetype ./list`.

Exit status: `0` when every input was identified, `1` when an input could not be read (a missing file, a directory, no permission; the other inputs are still reported), and `2` for bad usage, such as an unknown option or no input. With `--json`, an unreadable input becomes `{"path": "...", "error": "no such file"}` in the output array.

## Library

Add the package to your `package.blood`. Until there is a release tag, pin a commit:

```sh
blood pkg add github:coreyhaines31/blood-file-types@<commit-sha> --path filetypes
```

Then call it from any namespace:

```blood
namespace app

pub fn describe(head: [u8], file_name: str) -> str {
    let m = filetypes.identify(head, file_name)
    "${m.name} ${m.mime} ${m.method.label()}"
}

test "magic wins over the name" {
    assert describe(b"\x89PNG\r\n\x1a\n", "photo.jpg") == "png image/png magic"
}
```

The API:

- `filetypes.identify(head: [u8], file_name: str) -> filetypes.Match`: `file_name` may be `""` or a path; only its extension is used. Pass at most `filetypes.SNIFF_LEN` (65536) leading bytes; bytes past it are ignored, and most types need only the first 16.
- `filetypes.identify_bytes(head: [u8]) -> filetypes.Match`: the same with no name.
- `filetypes.Match { name, mime, ext, method }`, where `method` is `filetypes.Method` (`.Magic`, `.Extension`, `.Both`, `.Fallback`) and `method.label()` gives its lowercase name.
- `filetypes.all() -> Vec<filetypes.FileType>`: the whole table. `FileType` has `name`, `mime`, `ext`, `exts`, `parent`, `magic` and `description`, and derives `std.Json`.
- `filetypes.by_name(str)`, `filetypes.by_extension(str)` (any case, no dot) and `filetypes.extension_of(file_name)`.
- `filetypes.sniff(head) -> str`: just the magic signature check, `""` when none matches; `filetypes.looks_like_text(head) -> bool`: just the text check.

The library package declares `caps: []`: it does no I/O, so reading files is up to you. The CLI reads at most the first 64 KiB of each file with positioned reads, so file size does not matter.

## Limits of v1

- ZIP-based formats are recognized only from entries whose local headers fall inside the first 64 KiB. Past that, a ZIP is `zip` unless its extension says `docx`, `jar` and so on. A ZIP named `.docx` is reported as `docx` without checking its contents further.
- Legacy Microsoft Office files (`.doc`, `.xls`, `.ppt`, Compound File Binary), old pre-POSIX tar archives without the `ustar` magic, and MPEG-4 sub-profiles beyond the major and compatible brands listed above are not distinguished.
- An ID3 tag is read as MP3 unless FLAC follows it.
- JSON, CSV, Markdown and the other text formats are known only by extension. Text detection accepts UTF-8 and UTF-16 with a byte order mark; Latin-1 and other legacy encodings with high bytes are reported as `binary`.
- An extension is trusted when no signature matches: four random bytes named `song.mp3` are reported as `mp3` by `extension`, which the method makes visible.
- Tested on Linux x86-64. Blood also targets macOS arm64 and Linux arm64, but this project has not been run there.

## Data source and license

The signature table is not third-party data: it is code written for this project from the formats' public specifications, and MIME types follow the IANA Media Types registry. Nothing is copied from libmagic or shared-mime-info. [filetypes/NOTICE](filetypes/NOTICE) lists the specification consulted for each format.

The project is MIT licensed; see [LICENSE](LICENSE).

## Other Blood base libraries

- [blood-currency](https://github.com/coreyhaines31/blood-currency): looks up ISO 4217 currencies and their minor units, and rounds and formats an amount for a locale
- [blood-countries](https://github.com/coreyhaines31/blood-countries): normalizes country names and codes to ISO 3166 codes and lists states and provinces
- [blood-language-tags](https://github.com/coreyhaines31/blood-language-tags): parses and canonicalizes BCP 47 language tags and reports the language and script
- [blood-units](https://github.com/coreyhaines31/blood-units): converts and formats length, mass, volume, temperature, and data sizes
- [blood-holidays](https://github.com/coreyhaines31/blood-holidays): checks public holidays and business days for a country and adds a number of business days
- [blood-recurrence](https://github.com/coreyhaines31/blood-recurrence): parses an iCalendar RRULE and lists the dates it produces
- [blood-slugs](https://github.com/coreyhaines31/blood-slugs): turns a title into a URL slug, including accents and non-Latin scripts
- [blood-cron](https://github.com/coreyhaines31/blood-cron): parses a cron expression and returns the next run times
- [blood-test-data](https://github.com/coreyhaines31/blood-test-data): generates fake names, emails, addresses, and dates from a seed
