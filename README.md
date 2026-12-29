# Inko for Mac

Inko is a local writing app for novels and screenplays. Write in English, Chinese, or both. Chapters are saved on your Mac as Markdown files. No account is required.

This is a **download-only repository**. It distributes the compiled application and its checksum. It does not include the application source code or grant an open-source license. The bundled fonts include their own license notices.

## Inko 1.1.0 · Build 107

- Requires macOS 14 Sonoma or later on an Apple silicon Mac (M-series).
- This download does not run on Intel Macs, Windows, iPhone or iPad.
- This is a repackaged build of 1.1.0. It has a different checksum from the earlier archive. No new writing features were added.

**Before downloading:** This build is ad hoc signed. It has no Developer ID signature and has not been notarized by Apple. Gatekeeper may prevent it from opening, even if the checksum matches. If macOS blocks the app or you need a verified publisher, stop and wait for a signed, notarized build. Do not disable macOS security protections.

## Download and verify

In this repository's **Releases** section, open **v1.1.0** and download both files under **Assets** into the same folder.

- `Inko-1.1.0-macOS-arm64.zip` contains the Mac app.
- `SHA256SUMS.txt` contains the SHA-256 checksum.

GitHub's automatically generated “Source code” archives contain only the files in this download repository. They do not contain the app.

Open Terminal in the folder containing both downloads and run

```sh
shasum -a 256 -c SHA256SUMS.txt
```

The expected result is `Inko-1.1.0-macOS-arm64.zip: OK`. If verification fails, do not open the download. A matching checksum checks file integrity against the supplied list. It does not verify the publisher's identity.

## Install

1. If you already use Inko, save your work, back up your entire manuscript library and quit the app. Keep your previous copy until you have checked your manuscripts. Avoid opening a library created by a newer version in this build.
2. Double-click the verified ZIP in Finder. Drag `Inko.app` into Applications.
3. Open Inko from Applications. If macOS prevents it from opening, follow the safety note above.

Your library is separate from the app. Use **File → Open Manuscript Library** to locate it. Back up the whole library to preserve chapter order, character notes and earlier drafts.
