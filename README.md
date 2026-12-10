<table><tr>
<td><img src="https://github.com/Bedatty-Engineering.png" alt="Bedatty Engineering" width="80" /></td>
<td><h1>Counting Days</h1><p>An endless calendar that highlights today and tracks the year's progress.</p></td>
</tr></table>

[![License](https://img.shields.io/badge/license-GPL--3.0--only-2ea44f)](./LICENSE)
[![Live calendar](https://img.shields.io/badge/calendar-live-2ea44f)](https://calendar.bedatty.com/)

Counting Days is a dependency-free calendar website. It uses the visitor's
local date, lets them browse months without a fixed end date, and previews
seasonal themes. [Open the live calendar](https://calendar.bedatty.com/).

## 📚 Contents

- [Features](#-features)
- [How it works](#-how-it-works)
- [Seasonal theme previews](#-seasonal-theme-previews)
- [Local development](#-local-development)
- [Daily update and deployment](#-daily-update-and-deployment)
- [License](#-license)

## ✨ Features

- Shows today's date and day of the year using the visitor's local clock.
- Lets visitors move between months or return to today.
- Includes seasonal calendar themes with a preview mode.
- Runs as a static site with no build step or application dependencies.

## 🧭 How it works

```mermaid
flowchart LR
    Visitor[👩‍💻 Visitor] --> Browser[🌐 Static calendar in browser]
    Browser --> Date[📅 Visitor's local date]
    Browser --> Events[🎉 Calendar events and seasonal themes]
    Schedule[⏰ Daily GitHub Actions workflow] --> Data[🗓️ data/current-day.json]
    Data --> Pages[📦 GitHub Pages publishes main]
    Pages --> Browser
```

The browser calculates the displayed date from the visitor's local clock.
The scheduled workflow separately records its latest run in
`data/current-day.json`; that timestamp does not control the displayed date.
GitHub Pages serves the repository root from `main`.

## 🎨 Seasonal theme previews

Holiday themes activate automatically on their calendar dates. To preview a
theme at any time, add one of these values to the live calendar URL:

| Theme | Preview URL |
| --- | --- |
| Christmas | <https://calendar.bedatty.com/?preview=christmas> |
| New Year | <https://calendar.bedatty.com/?preview=new-year> |
| Valentine's Day | <https://calendar.bedatty.com/?preview=valentines> |
| Halloween | <https://calendar.bedatty.com/?preview=halloween> |
| Easter | <https://calendar.bedatty.com/?preview=easter> |

Preview mode changes the seasonal visuals and label, not today's date or the
calendar events.

## 🛠️ Local development

There is no build or dependency-install step. Serve the repository root:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## 🚀 Daily update and deployment

The `daily-calendar` workflow runs every day at **06:00 and 17:00 São Paulo time**. It writes the date and update time in the `America/Sao_Paulo` time zone to `data/current-day.json` and creates a signed commit when that data changes. You can also start the workflow manually from the **Actions** tab.

The workflow requires these repository Actions secrets:

| Secret | Configuration |
| --- | --- |
| `USER_TOKEN` | Fine-grained personal access token with **Contents: Read and write** access to this repository. |
| `USER_SSH_SIGNING_KEY` | Private SSH signing key. Register the matching public key on GitHub as a **Signing key**. |

The workflow gets the commit author name and ID-based `noreply` email from the authenticated GitHub account. It does not use a personal email address. See GitHub's documentation for the [authenticated-user endpoint](https://docs.github.com/en/rest/users/users#get-the-authenticated-user) and [noreply email addresses](https://docs.github.com/en/account-and-profile/reference/email-addresses-reference#noreply-email-addresses).

GitHub Pages publishes the repository root from `main`, with HTTPS enforced. The live site is available at [calendar.bedatty.com](https://calendar.bedatty.com/).

## 📦 Releases

Stable releases are created from conventional commits merged into main. Release notes use emoji categories and credit the pull request author beside each change. See [GitHub Releases](https://github.com/Bedatty-Engineering/counting-days/releases) for published versions.

## 📄 License

Copyright (C) 2026 Lucas C. Bedatty. Licensed under the [GNU General Public License v3.0 only](LICENSE) (`GPL-3.0-only`).

---

<p align="center">
  <a href="https://github.com/Bedatty-Engineering"><strong>Bedatty Engineering</strong></a> — personal projects and experiments<br />
  <sub>Thank you for stopping by.</sub>
</p>
