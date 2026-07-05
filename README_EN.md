# LocalVault

A local media preview, organization, and archive manager built with Python and React. It is designed for personal desktop use, local browser workflows, source-level customization, and development experiments.

[简体中文](README.md)

## Project Positioning

LocalVault provides local media link parsing, preview, download task management, and file organization. It focuses on personal research, local archiving, and workflow customization. User settings, session data, and download history stay on the user's machine and are not uploaded to a project-hosted service.

This repository is the Python service edition. It is suitable for browser access mode, source customization, script integration, and local service experiments. A Rust / Tauri desktop edition is available in the same project family for users who prefer a packaged desktop experience.

## License

This project is licensed under the **[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/)** license. Current versions are available only for personal, non-commercial learning, research, academic discussion, and testing. Commercial distribution, commercial integration, paid download services, hosted services, data resale, and any direct or indirect revenue-generating activity are prohibited. See the [LICENSE](LICENSE) file in the project root.

## Use Boundaries

Use this project only in scenarios where you have the legal right to access, use, and save the relevant content. Users are responsible for ensuring that their usage complies with applicable laws, copyright rules, service terms, cybersecurity requirements, and data protection requirements.

Recommended principles:

- Use the project only for personal learning, research, testing, and local organization, not as a service for third parties.
- Process only content that you own, are authorized to use, or are allowed to access and save in the current context.
- Do not use the project for commercial distribution, commercial integration, paid processing, hosted services, data resale, or other revenue-generating use.
- Do not collect, store, or distribute data unrelated to your stated purpose; if data must be saved, keep it minimal and remove it when no longer needed.
- Do not publicly share Cookies, tokens, account data, download history, debug logs, or files containing personal information.
- Run the project locally or in a trusted environment by default; if remote access is required, configure authentication, access control, and network isolation.
- Respect content creators, copyright holders, service providers, and third-party rights.

If you are unsure whether a scenario is appropriate, stop using the project and seek professional advice first.

## Features

- Parse media links and extract previewable content.
- Preview common media types such as videos, image sets, and audio.
- Manage single downloads and batch download tasks.
- Track progress, retry failed tasks, keep history, and manage local files.
- Organize archive folders by source, list, time, or custom rules.
- Run as a desktop window, local browser app, or headless service.
- Manage local settings, download directory, task history, and cache.
- Extend the React frontend and Python service code.

## Installation

If you use a prebuilt package, download the package for your operating system and run or extract it. Update metadata and signature files are usually not needed for manual installation.

If macOS says the developer cannot be verified, confirm that the source is trusted and run:

```bash
sudo xattr -rd com.apple.quarantine /path/to/LocalVault.app
```

## First Use

1. Open Settings and configure the download directory and required local options.
2. Configure session state through browser import, built-in login, or manual input when needed.
3. Paste a link, open a list, or use a search entry to load content.
4. Preview content before downloading a single item or creating a batch task.
5. Monitor progress in the task panel and manage archived files in the local file view.

## Run From Source

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

pip install -r requirements.txt
npm --prefix frontend install
npm --prefix frontend run build
python main.py
```

Browser / headless mode:

```bash
python -m src.web.web_app
```

Frontend development:

```bash
npm --prefix frontend run dev
```

## Data and Privacy

- Cookies, settings, download history, cache, and local files stay on your machine by default.
- The project does not provide a public cloud service and does not upload local configuration to a project-hosted server.
- Some capabilities may depend on a valid session or browser state; keep these credentials private.
- Regularly remove cache, history, and downloaded content that is no longer needed.
- If you run the service on a LAN, server, or reverse proxy, configure access control yourself.
- If a feature stops working, check session validity, network access, target content permissions, and local settings first.

## FAQ

### What if content cannot be loaded?

Confirm that the link works in a normal browser session, then check session state, network access, and target content permissions.

### What if downloads are slow or fail?

Speed depends on network conditions, resource availability, concurrency settings, and session state. Try reducing concurrency, refreshing credentials, or retrying later.

### Why are already-downloaded items skipped?

The app records downloaded items and checks local files to avoid duplicate downloads. If you moved files manually, verify the active directory in the local file view.

### Can it run on a Linux server?

Yes. Browser / headless mode is usually more suitable than desktop mode. If you expose it remotely, handle authentication, reverse proxying, network isolation, and credential exposure risks yourself.

## Development Stack

| Area | Technology |
|:---|:---|
| Desktop window | pywebview |
| Local service | Flask, Flask-SocketIO |
| Download tasks | asyncio, aiohttp, requests |
| Frontend | React, Vite, TypeScript, Tailwind CSS |
| Packaging | PyInstaller |

## Feedback and Contributions

Issues, suggestions, and Pull Requests are welcome. Please include environment details, reproduction steps, expected behavior, and actual behavior when reporting a problem.

## Disclaimer

1. This project is provided "as is", without any express or implied warranty, including availability, stability, accuracy, completeness, or fitness for a particular purpose.
2. Users are responsible for ensuring they have a lawful basis for their usage and for all consequences arising from configuration, operation, distribution, storage, or use of content.
3. The maintainers do not participate in users' specific usage and are not responsible for consequences caused by users processing, storing, distributing, or using third-party content.
4. The maintainers do not encourage, support, or authorize infringement of third-party rights, violation of laws, violation of service terms, or revenue-generating use of this project.
