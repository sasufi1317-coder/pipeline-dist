# pipeline-dist

Encrypted analysis pipelines served to the desktop/PWA apps at runtime.

Files are AES-encrypted (Fernet) blobs — useless without the app's pipeline key.
The apps fetch the raw URL of the file they need, decrypt in memory, and run it.
To publish an update, replace the `.enc` here and push: every install picks it
up on its next run. No reinstall, no per-machine config change.
