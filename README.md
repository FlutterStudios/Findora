# Findora: Smart File Manager

Android file management built around fast, organized access to local content.

## Product overview

Finding a document on a phone should not require remembering its exact folder. Findora combines browsing, search, content indexing, file previews and everyday file operations in one application.

## Key features

- Browse files by folder or category; search names and supported document content.
- Maintain favorites, recent activity and file previews.
- Organize, copy and manage local files and archives.
- Keep the local search index current as files change.

## Engineering case study

| Challenge | Approach |
| --- | --- |
| Search across many files | Persistent SQLite index with background scanning and content extraction. |
| Detect changes outside the app | Android MediaStore, FileObserver and ContentObserver integration with reconciliation. |
| Respect Android storage boundaries | Storage Access Framework and permission-aware native file operations. |
| Preview different file formats | Dedicated preview components and platform-specific media integration. |

**Architecture:** Flutter interface → Dart services and repositories → SQLite index / Kotlin platform channels → Android storage and media APIs.

## Technology stack

Flutter · Dart · Kotlin · SQLite · Android SDK · MediaStore · WorkManager · Storage Access Framework

## Validation and release status

Development builds have been tested on Android hardware, with separate checks for indexing, file operations and responsive layouts. Public release and store availability are not claimed.

This is a documentation-only showcase. No application source code or APKs are distributed here. A Google Play link will be added when the app is publicly available.
