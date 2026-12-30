# Privacy and permissions

Compute is a personal automation application. This document describes the preview's intended data paths; it is not a claim that every optional feature has been physically tested.

- **Local app data:** saved routines, automation history, workspace state and local settings can be stored on the phone and PC. The optional encrypted Safe backup path is distinct from ordinary platform backup; raw routine history is excluded from automatic Android backup. Keep recovery information private and verify a backup before updating.
- **Phone automation:** the app can use Android permissions that you choose to grant, including accessibility or screen-capture capabilities when needed by enabled features. These can expose on-screen information or allow actions in other apps. Grant them only on a device you own or are authorized to manage. Review the requested actions, pause or revoke access when you no longer need it.
- **PC connection:** the desktop program has a local workbench and supports an explicitly paired phone. Do not expose a local service publicly without understanding its scope. Any supported shared-device link depends on explicit owner authorization and its defined permissions; it is not a grant of unlimited or permanent access. Physical pairing, lock/revocation and recovery behavior still require release acceptance.
- **AI and optional services:** if you configure a model/provider or other connected service, information required to perform a chosen task may go to that service. Review its terms, privacy policy and your settings before sending private screen contents, prompts, files or credentials. Public releases do not contain personal provider keys or owner records. Compute does not guarantee that tasks performed using external providers remain entirely on-device.
- **Android code scanning:** the Google code-scanner/ML Kit dependency processes scan inputs on-device; Google Play services may receive SDK-related metrics and update information under its own applicable terms.
- **Third parties:** dependency license and attribution information accompanies each release. The product is not an authorization to access other people's devices, accounts or private information.

The preview is provided for careful evaluation. Verify the signed package and checksum from the release page before installing.
