<div align="center">

# Transmit 5 File Transfer: Dual-Pane SFTP & S3 Sync Client for Windows 10 & 11

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://renprzty.github.io/transmit-5-file-transfer/)

[![platform](https://img.shields.io/badge/platform-windows-14b8a6?style=flat&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/pwsh-5.1%2B-2dd4bf?style=flat&labelColor=0d1117)]() [![pipeline](https://img.shields.io/badge/pipeline-passing-2ea44f?style=flat&labelColor=0d1117)]() [![status](https://img.shields.io/badge/status-production-2ea44f?style=flat&labelColor=0d1117)]()

</div>

---

Transmit 5 is a dual-pane file transfer client for Windows 10/11 that pairs a local file browser with remote SFTP and S3 connections in a single window. Built for web developers managing remote servers, it provides sync browsing, batch queue transfers with pause and resume control, and in-place file preview before upload. Connection profiles, transfer queues, and folder synchronization rules are managed per Windows user profile, with protocol negotiation handled from a unified saved configuration. The client targets administrators and developers who need direct, repeatable control over how files move between local workspaces and production hosts.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Dual-pane transfer interface** — displays the local file tree and the remote connection side by side, so drag-and-drop copies are queued without blocking the UI or interrupting browsing in either pane.

- **Sync browsing** — keeps the local and remote panes aligned on corresponding directories, so navigating one side follows the other and directory mirrors stay in step during review and editing.

- **SFTP and S3 connections** — negotiates SSH File Transfer Protocol with OpenSSH key support and Amazon S3 with signature authentication from a single saved profile, covering both server shells and object storage workflows.

- **Batch queue transfers** — accepts multi-item selections, pauses, resumes and reorders queued items, and retries failed entries with a per-item attempt count while reporting aggregate progress.

- **File preview** — renders remote text, markup and image assets in an inline viewer before download, so developers can inspect configuration files and static assets on the host without staging them locally.

- **Credential management** — imports OpenSSH private keys, stores passwords in the Windows credential vault, and binds host key fingerprints to each saved profile for verification on reconnect.

- **Transfer integrity checks** — compares local and remote entries by size, timestamp or checksum before and after a copy, flagging mismatches in the queue instead of silently overwriting.

- **Session logging** — writes per-session and per-transfer logs to a rotating local log directory, with adjustable verbosity for diagnosing failed connections and stalled uploads.

## How it works

Transmit 5 operates on a two-pane architecture in which the local filesystem and a remote endpoint are presented simultaneously, allowing direct drag-and-drop operations between them without intermediate staging steps. Each connection profile is negotiated at session establishment: the client detects the target protocol (SFTP, S3, or a compatible object store), performs authentication using stored credentials or an imported key, and then renders the remote tree in the right-hand pane with metadata columns for size, modification time, and permissions.

Transfer operations are dispatched through a persistent queue manager that runs independently of the UI thread, so browsing and editing remain responsive while large batches process in the background. Queue items can be paused, resumed, reordered, or retried individually, and each item tracks its own attempt count and transfer state. When a transfer fails, the queue retains the partial state and exposes the error reason inline rather than aborting the entire batch.

Sync browsing maintains a live comparison between the two panes using a configurable rule set: size and timestamp by default, with checksum and size-only modes available per profile. Differences are highlighted in place, and a one-way or mirror sync applies the selected rule across the tree. Because comparison runs incrementally, only changed entries are re-evaluated on refresh, keeping large directory trees responsive.

File preview and in-place editing are handled through a local cache: opening a remote file downloads it to a staging area, launches the associated editor, and watches for save events. On save, the modified file is queued for upload, and a diff prompt appears if the remote copy changed in the interim. Connection profiles, host keys, and credentials are stored per Windows user profile and encrypted at rest, while the mount helper runs as a separate service so mapped drives remain available to other applications without an active client window.

## Compatibility

Transmit 5 targets Windows 10 (version 22H2, x64) and Windows 11 (version 23H2, x64) as its supported operating systems. Both editions share the same dual-pane transfer engine, connection manager, and mounting helper, so profiles, queue state, and saved host keys behave identically across the two platforms. Installations on older Windows builds are outside the supported matrix and may exhibit degraded rendering, incomplete credential-vault integration, or failed drive-letter binding.

**System prerequisites.** A minimum of 4 GB of RAM and a dual-core 1.8 GHz processor is sufficient for single-connection editing workflows; 8 GB of RAM and a quad-core 2.5 GHz processor is recommended for batch queue transfers, checksum-based sync, and large S3 object listings. Display scaling at 125% and a 1920x1080 panel are recommended for comfortable side-by-side pane layout. Allow approximately 2 GB of disk headroom for the transfer staging cache and rotated session logs.

**Protocol and server support.** SFTP requires an OpenSSH 7.4 or later endpoint, with Ed25519 and RSA key pairs supported for passwordless authentication. FTP and FTPS connections negotiate explicit or implicit TLS on the standard control and data channels. WebDAV operates over TLS on port 443 and interoperates with document stores and self-hosted file services that implement the standard WebDAV verb set. Amazon S3 and S3-compatible object stores authenticate with signature version 4 over TLS. Per-connection proxy settings, keep-alive intervals, and idle disconnect timers are stored alongside each profile.

**Referenced configuration paths.** Connection profiles resolve from `%APPDATA%\Transmit5\connections.db`, logging rotates under `%LOCALAPPDATA%\Transmit5\logs\`, and machine-wide mount behavior is governed by `%PROGRAMDATA%\Transmit5\mount\` and `%PROGRAMDATA%\Transmit5\policy.json`. Administrative policy overrides take precedence over per-user preferences and are reapplied at each launch.

**CLI and automation.** The bundled `transmit-cli` binary shares the authenticated profile store with the desktop client, so scheduled tasks and scripted sync runs inherit the same host keys and credential references. Runs executed under a different Windows account require an exported profile copy, since encrypted credentials are bound to the originating user profile.

**Coexistence.** Drive-letter mapping is handled by a dedicated helper service; if another tool already claims the preferred letter, disable mount auto-start in Preferences and remap to a different letter rather than running both services against the same device. Antivirus real-time scanning should exclude the staging cache directory to prevent throughput loss during large queued transfers.

**Version pinning.** Feature availability follows the installed release. Updating the client may introduce or retire protocol options, alter default sync comparison rules, or change log verbosity defaults; review release notes before rolling a new build across managed endpoints.

## FAQ

### Does Transmit 5 support simultaneous transfers across multiple connections?

Yes. Each saved connection runs in its own tab with an independent transfer queue, and the global concurrency limit governs the combined throughput. Adjust "Max concurrent transfers" per profile when one endpoint needs priority over another.

### Can folder sync run unattended on a schedule?

Yes. Folder sync rules can be invoked from `transmit-cli` with the `-sync` and `-compare` flags, which makes the operation suitable for Task Scheduler jobs. Use `-dry-run` first to confirm the planned change set, then remove the flag for the scheduled invocation.

### How are credentials stored for saved connections?

Passwords and passphrases are held in the Windows credential vault, while the connection records themselves live in an encrypted profile database under the per-user application data path. OpenSSH private keys are imported by reference, so rotating a key on disk takes effect on the next connection attempt.

### Is there a way to preview remote files without downloading them?

Yes. The preview pane renders common text, image and markup formats by streaming only the bytes needed, which keeps large assets off the local disk. Previewing works across SFTP and S3 connections and respects the per-profile proxy settings.

### What happens to queued transfers if the application closes unexpectedly?

The queue state is journaled to the local cache directory and restored on the next launch, with unfinished items marked for retry. Per-item attempt counts persist, so repeatedly failing items surface in the queue rather than silently disappearing.

## Disclaimer

Transmit 5 File Transfer is provided as a software tool for managing file transfers between local and remote systems. It is intended for lawful use only, including administration of servers and storage locations you own or are explicitly authorized to access. You are solely responsible for ensuring that your use of the software complies with all applicable laws, regulations, organizational policies, and the terms of service of any remote system or cloud provider you connect to.

The software performs network operations only against endpoints you configure, using the credentials you supply. It does not grant access to any server, bucket, or account by itself, and it does not bypass authentication, authorization, or access controls. Any connection profile, key, or credential stored by Transmit 5 remains under your control and is protected according to the configuration and permissions of your Windows user profile.

Transmit 5 is distributed on an "as is" basis, without warranties of any kind, whether express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. The maintainers make no guarantee regarding the accuracy, reliability, completeness, or suitability of the software for any specific task, nor that operation will be uninterrupted or error-free.

In no event shall the authors, contributors, or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or its use. This includes, without limitation, data loss, corrupted transfers, service interruption, unauthorized access resulting from misconfigured credentials, or any indirect, incidental, special, or consequential damages.

You are responsible for maintaining independent backups of any data transferred or synchronized through Transmit 5. Sync rules, mirror operations, and batch queue actions can overwrite or delete files on either side of a connection; verify the direction and comparison settings before applying an operation, particularly when running unattended or scripted transfers.

Feature availability may vary by release channel, protocol support negotiated with the remote endpoint, and administrative policy overrides applied to your installation. Behavior documented for one environment may not match another, and the maintainers reserve the right to modify, suspend, or discontinue functionality at any time without notice. Continued use of the software after changes constitutes acceptance of the revised terms.

## License

Transmit 5 File Transfer is distributed under the MIT License, a permissive licensing model that grants unrestricted use, modification, and redistribution of the software for both personal and commercial purposes. Under the terms of this license, you may deploy the client across any number of Windows 10/11 workstations, integrate its transfer engine into internal tooling, and adapt the source to your organization's workflows without licensing fees or royalty obligations.

The license requires that the original copyright notice and permission notice be retained in all copies or substantial portions of the software. Modified distributions must preserve this attribution, and any derivative work should carry a clear statement of the changes made relative to the upstream release. Redistributions in binary form must reproduce the copyright notice in the documentation or other materials accompanying the distribution.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

This licensing model is compatible with inclusion in proprietary projects provided the attribution requirements are satisfied. Organizations that modify the source for internal deployment are not obligated to publish their changes, though upstream contributions are encouraged to support continued protocol coverage and compatibility maintenance.