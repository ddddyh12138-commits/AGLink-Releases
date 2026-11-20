# AG Link Releases

This repository publishes signed AG Link installers and the signed `latest.json` update manifest.

- Installers are distributed through GitHub Releases.
- The update client verifies HTTPS, version, SHA-256, size limits and an RSA-signed manifest before running an update.
- Existing 1.5 installations must install 1.6 manually once; 1.6 and later can discover future releases automatically.