# IndicoDataFusion

**IndicoDataFusion (IDF)** is a cross-platform desktop application for
bringing an Indico event's programme, contributions, abstracts, reviews,
and local research notes into one fast, searchable workspace. It runs as
a native application on Windows, macOS, and Linux, and can work from
live Indico data or an exported abstracts file.

[Download a release](https://github.com/IndicoDataFusion/IDF-App/releases)
· [Report an issue](https://github.com/IndicoDataFusion/IDF-App/issues)
· [MIT license](LICENSE)

This repository publishes IDF binaries and documentation. Application
source and development instructions belong in the IDF repository.

This guide applies to IDF **3.1.0 and later**.

## What it does

- Browse event information, abstracts, contributions, sessions, tracks,
  people, attachments, and custom fields in table or card views.
- Search, sort, and filter large abstract and contribution lists,
  including configurable extracted custom-field columns.
- Keep private, local metadata—stars, tags, and notes—for abstracts and
  contributions. Metadata is stored in a local SQLite database and is
  scoped to the active data source.
- Use live Indico data with an API token, or load a packed `.idfa` abstracts
  export for file-based/offline browsing.
- Manage event registrations: browse every registration form and its
  fields, and mark registrations as paid or unpaid in Indico.
- Optionally link a Cvent event to pair Cvent attendees with their
  Indico registrations and compare payments side by side.
- Review assigned abstracts with your Indico reviewer permissions;
  submit or update reviews, proposed actions, priorities, comments, and
  related-abstract choices in a dedicated review workspace with an assigned
  queue, drafts, keyboard shortcuts, and progress metrics.
- Analyse abstract submissions, affiliations, countries and continents,
  review activity, ratings, tracks, and word frequencies with
  interactive charts.
- Configure a proceedings site to derive and validate paper and
  talk-slides links for contributions. Track paper and slides editing
  status, editors, and revisions when your token can read those lists.
- Ask an optional LLM assistant questions about loaded conference data.
  It can query a read-only in-memory data snapshot, generate charts,
  inspect linked PDFs, stream answers, and retain local chat sessions.
- Cache API responses locally, manage cache freshness and size, and
  export/import encrypted configuration backups.

## Install

Download the package for your platform from the
[releases page](https://github.com/IndicoDataFusion/IDF-App/releases),
then follow the normal installer flow for your operating system.

- **Windows:** Run the downloaded installer. If Windows marks an
  unsigned download as blocked, open the file’s Properties and choose
  **Unblock** before installing.
- **macOS:** Open the downloaded package. If macOS quarantines it,
  remove the quarantine attribute using the command shown in the release
  notes, then run the package again.
- **Linux:** Choose `gtk4` for GTK 4.10 or newer and WebKitGTK 6.0
  (such as Ubuntu 24.04 or Debian 13), requires
  glibc 2.34 or newer. Make an AppImage executable before opening it.
  Binary tarballs use system libraries; install the GTK and WebKitGTK
  packages required by your chosen build.

On first launch, IDF creates a platform-appropriate configuration file
from the embedded sample and opens the setup wizard when a usable source
is not available. You can also choose a configuration explicitly:

```sh
idf --config /path/to/config.yml
```

The `IDF_CONFIG_PATH` environment variable takes precedence over
`--config`; this is useful for separate work and test configurations.

## Quick start

1. Launch IDF and choose a route in **Get started**: **Connect to an
   Indico event**, **Open an abstracts file**, or import a configuration
   backup.
2. For live data, paste the event page URL and choose a saved token or
   enter your own. For a file, select the organizer's `.idfa` export;
   add your own Indico token if you will review.
3. Choose **Check connection** and confirm the account, event, and access
   shown. Choose **Save & open** (or **Check & save** if needed).
4. Open the available event tabs. Use the source switcher at the left
   of the tab bar to change events, or **Settings → Data Sources** to
   manage them.

An abstracts file opens for reading without a token or Indico connection.
New `.idfa` exports supply their server and event details automatically.
Abstract text remains a snapshot; refreshing reviews does not update it.

## User guide

### Configure a live Indico source

Create an API token in Indico under **My Profile → API Tokens**. Its
effective access is determined by your roles and permissions on the
event, so use an account that has the access you need. The setup wizard
links to the server's token page and explains the scopes to select:

| Scope label in Indico | Purpose |
| --- | --- |
| **User information (read only)** | Identify the token's account. |
| **Classic API (read only)** | Read event information and contributions. |
| **Everything (only GET)** | Load abstracts and review assignments, subject to event permissions. |
| **Everything (all methods)** | Submit and update reviews. |

Registration management also requires the appropriate registration scope
and event role. Reviewers must use their own token; a read-only token
can load reviews but cannot save them.

In IDF, open **Settings → Data Sources**, expand **API Tokens**, and add
an entry with a memorable name, the Indico base URL, username, and token
secret. Next, add a data source, choose **Live Indico API** under
**Abstracts source**, and supply:

| Field | Purpose |
| --- | --- |
| **Name** | Local label for the source, such as `myconf-2026`. |
| **Base URL** | Indico server root, for example `https://indico.example.org`. |
| **Event ID** | Numeric event ID from the Indico event URL. |
| **API Token** | The saved token entry to use for API requests. |
| **Abstracts File** | Choose **Abstracts file** to load a `.idfa` export or legacy JSON instead of live abstracts. |
| **Proceedings URL** | Optional published proceedings root for paper and slides links. |
| **Cvent Event** | Optional Cvent event code whose attendees are matched against the registrations (see below). |
| **Cvent API Token** | The saved token entry holding the Cvent client credentials. |
| **Ref # Question ID** | Optional; pins the Cvent question that asks for the Indico Ref #. |

You can keep multiple sources and choose **Set active** from this panel.
Source descriptions, tags, and favourites help organise a larger
collection.

### Manage registrations

With an account that manages the event's registrations, open the
**Registrations** tab. IDF gathers every registration form
of the event, with tabs per form, column filters, and a details dialog
that lists all of the registrant's form fields.

Registrations **Awaiting payment** offer **Mark as paid**, which records
a manual payment in Indico; paid registrations offer **Mark as unpaid**.
Both change the live event only after a confirmation, and Indico may
email the registrant. Marking a registration unpaid refunds nothing:
handle refunds of online payments with the payment provider. Refresh
the page to re-read the registrations from Indico.

### Link a Cvent event to the registrations

When attendees also register in Cvent, IDF can pair each Cvent attendee
with their Indico registration and show the Cvent payment next to it on
the **Registrations** page.

1. In Cvent, create REST API client credentials (client ID and secret)
   that can read events, attendees, event questions, orders, and
   transactions.
2. In **Settings → Data Sources → API Tokens**, add an entry for them:

   | Token field | Value |
   | --- | --- |
   | **Name** | Any label, such as `myconf-cvent`. |
   | **Base URL** | The Cvent API: `https://api-platform.cvent.com/ea` (EU: `https://api-platform-eur.cvent.com/ea`). |
   | **Username** | The Cvent **client ID**. |
   | **Token** | The Cvent **client secret**; it is stored in the OS keyring. |

3. Edit the Indico data source, enter the **Cvent Event** code (the short
   code in the Cvent event, such as `EXAMPLECODE`), and pick that token as
   the **Cvent API Token**. Clear the event code to turn the link off.

The **ⓘ Cvent** button in the API Tokens panel, and the help link next to
the data source's Cvent fields, repeat these steps inside the app.

Each Cvent attendee is matched to one registration:

1. **By Ref #** — the attendee's answer to the Cvent question asking for
   their Indico registration reference number is looked up as the
   registration's `#` id (spaces and a `Ref`, `:` or `#` prefix are
   ignored). The question is found by its text; set **Ref # Question ID**
   if it is worded differently. A Ref # hit whose name differs is still
   paired but marked **Ref #, check name**.
2. **By full name** — only when the Ref # is missing or matches nothing.
   Accents, case, punctuation, and word order are ignored; several
   registrations with the same name are reported as ambiguous.

A registration is paired with at most one attendee. The table gains
**Cvent Ref#**, **Cvent payment**, **Cvent paid**, **Member type**,
**Visa letter**, and **Guests** columns. Payment states include paid,
due, waived for fully discounted orders, and cancelled. The details
dialog includes attendee contact and form data, orders, discounts, and
guest links. Unmatched attendees appear as **Cvent only** rows, with a
form view of their own; guests registered by another attendee are marked.

Registrations paid in Cvent but still **Awaiting payment** in Indico are
highlighted and can be shown with the **Paid in Cvent, unpaid in Indico**
filter. IDF never changes Indico on its own: use **Mark as paid** to record
the payment, after checking the amounts in the confirmation. Refreshing
the Registrations page also re-reads Cvent.

See the [registration and Cvent data management slides](https://indicodatafusion.github.io/IDF-App/slides/cvent-sync/)
for a walkthrough.

### Browse and organise the programme

Use **Abstracts** and **Contributions** to move between table and card
views, filter the data, and open detailed records. Details expose
associated people, tracks, sessions, attachments, links, reviews, and
Indico fields when they are available to the active account.

Star an item or add private tags and notes as you work. The metadata
views in Settings gather these annotations across sources, making it
easy to return to a shortlist later. The **Columns** settings tab can
expose selected Indico abstract custom fields as ordinary table columns.

For published proceedings, set a source’s **Proceedings URL** and
optional talk-suffix. IDF can construct expected paper and slides URLs,
check them, and attach valid links to contributions.

### Review abstracts

Load the organizer's `.idfa` file, add your own reviewer token, and
confirm the event and account. IDF uses these modes:

| Mode | Behaviour |
| --- | --- |
| **Live API** | Fetches live event data; the Abstracts and Registrations tabs depend on the token's access. |
| **Review** | Reads abstracts from a file and uses Indico for your assignments, personal reviews, and submissions. |
| **Reading** | Reads a file without reviewing access; the page explains whether a token is missing, rejected, or lacks the required role, or the event does not match. |

Review and Reading modes hide Contributions and Registrations, other
reviewers' reviews, scores, and aggregate priority totals. Click your
profile picture to check the active account and event access; **Check
again** rechecks permissions. Offline, Review Mode can persist until
Indico can be reached; it does not by itself prove write access.

To review one abstract, click **Submit Review** or **Update Review** in
the abstract table, card view, or abstract details. A review dialog opens
in the main window (v3.1.4 and later) and closes after a successful save;
closing it earlier discards unsaved edits.

In **Abstracts → My Reviews**, work through your assigned queue beside
the review form in the review workspace. Both use the same form: select
the track, choose Neither, First, or Second priority when offered, propose
an action, add a comment, and **Submit** or **Update**. IDF saves
First/Second priority questions; it does not save arbitrary event review
questions. Additional actions and targets depend on both Indico and the
export policy. Saved reviews go directly to Indico and require network
access.

First and Second share a per-reviewer, per-track vote cap carried by the
file (default 10). At the cap, an existing vote can move between First
and Second, but another priority vote cannot be added. **Metrics**
shows progress and votes used per track. In the workspace, unsaved
edits stay as local drafts until saved or cancelled; **Next after save**
advances after a successful save. Press **?** in the dedicated review
window for shortcuts.

See the [reviewer slides](https://indicodatafusion.github.io/IDF-App/slides/review-mode/) and
[abstract manager slides](https://indicodatafusion.github.io/IDF-App/slides/review-mode/manager/)
for walkthroughs.

### Work from an abstracts export

From a live source with abstract-management access, open **Settings →
Import/Export → Export Abstracts Data**. Checked redaction boxes remove
fields. **Default** selects every redaction field except custom fields;
inspect custom fields, author information, and identifying text before
sharing. Default redaction does not guarantee anonymous abstracts.

Set **Priority votes per track** (1–1000, default 10), and independently
enable **Change tracks**, **Mark as duplicate**, and **Merge** proposals
if needed. Choose **Export Abstracts** to save a packed `.idfa` file.
The export fetches all abstracts directly from Indico, regardless of
table filters or selections. It includes the server, event, export date,
and policy. A checksum detects changes; it does not encrypt the file.

Recipients choose **Open an abstracts file** in the setup wizard, or
set **Abstracts file** on an existing source. Check the displayed event,
server, date, and count before use. A new source inherits the file's
event; existing sources reject a file from another server or event.
An altered `.idfa` file is refused. Legacy JSON files still open, but
their vote caps are ignored and the default applies. `.idfa` requires
IDF 3.1.0 or later.

Re-export when abstract content or policy changes. Recipients replace
the file on their existing source and choose **Apply**. In Live API
mode, **Abstracts → Charts → Reviews → Vote Cap** audits all reviewers
against the source's last export cap (default 10 if never exported),
including votes cast directly in Indico.

**Export Contributions Data** writes cached contributions to JSON for
sharing or downstream tools; refresh contributions first for current
data. By default it removes author/speaker emails, access-control lists,
and minutes. This export cannot be loaded back as a data source.

### Analyse data and charts

The charts associated with abstract data include:

- affiliation breakdowns by institution, country, and continent, with
  configurable institution aliases and continent mappings;
- abstract submission trends by day, week, or month, in per-period or
  cumulative form;
- a configurable word cloud with plural normalisation and excluded
  words; and
- review analysis, when review data is available: reviewer, track,
  action, rating, timeline, matrix, and vote-cap views in Live API mode.
  Personal review progress is in the review workspace’s **Metrics** tab.

Use **Settings → Affiliation Map** to maintain canonical institution
names and aliases. Chart preferences, excluded words, and affiliation
mappings are saved in your configuration.

### Use the AI assistant (optional)

The **AI Assistant** is disabled until you configure a model under
**Settings → LLM**. IDF supports:

- OpenAI-compatible APIs, including OpenAI, vLLM, Ollama-compatible
  endpoints, llama.cpp, and similar local servers;
- Google Gemini; and
- Anthropic Claude.

Create or reuse an API-token entry for cloud providers, add a named
model profile, and make it active. In the assistant, choose which loaded
contexts to include—abstracts, contributions, reviews, and tracks—then
ask a question. The assistant can use a read-only conference-data query
tool, create inline charts, and retrieve text from linked PDFs when
asked. In Review and Reading modes, the assistant receives only the
mode-visible abstract data and your own reviews, without contributions
or sessions; in Live API mode it gets no abstracts if the token is
denied abstract-management access.

Chat sessions and assistant metadata are stored locally. Sending a
prompt to a cloud model sends the selected context and your conversation
to that provider, so select only data you are authorised to share and
follow your organisation’s data-handling policy.

### Manage local data and backups

**Settings → Cache** shows cached API entries, their age, disk usage,
and data-source grouping. Refresh a record or clear cache entries when
fresh data is needed. Default cache settings are a 24-hour TTL and 100
MB maximum size; both are configurable.

**Settings → Import/Export** can save a complete encrypted `.idfc`
configuration backup. This includes configuration and API-token secrets
retrieved from the keyring, encrypted using AES-256-GCM with a
password-derived key. Treat an export like a password-manager backup:
use a strong password and share it only through an approved channel.

## Security and local storage

- Indico and LLM token secrets are stored in the operating-system
  keyring whenever possible, not as plaintext in the YAML configuration.
- API responses are cached on disk; private stars, tags, notes, and LLM
  session history are stored locally in SQLite.
- Abstracts exports (`.idfa` and legacy JSON) may contain sensitive
  conference information. Apply redaction before sharing them and store them according to your
  conference policy.

## Configuration reference

The UI is the recommended way to manage configuration. This abbreviated
YAML example shows the essential shape of a live source:

```yaml
data-source:
  use: myconf-2026

cache:
  ttl: 24h
  max_size: 100MB

api-tokens:
  - name: indico-myconf
    base_url: https://indico.example.org
    username: your-username
    token: "" # Secret is stored in the OS keyring.

myconf-2026:
  indico: true
  base_url: https://indico.example.org
  event_id: 42
  api_token_name: indico-myconf
  timeout: 60s
  # abstracts_file: /path/to/abstracts.idfa
  # proceedings_url: https://proceedings.example.org/myconf2026/
  # proceedings_talk_suffix: talk
  # cvent:                      # optional: match Cvent attendees to registrations
  #   event: EXAMPLECODE        # Cvent event code (or uuid)
  #   api_token_name: myconf-cvent
  #   ref_question_id: ""       # optional; default: detect the Ref # question by text
```

For a Cvent link, the `api-tokens` entry holds the Cvent client
credentials: `base_url` is the Cvent API, `username` the client ID, and
the token the client secret:

```yaml
api-tokens:
  - name: myconf-cvent
    base_url: https://api-platform.cvent.com/ea
    username: your-cvent-client-id
    token: "" # Client secret is stored in the OS keyring.
```

`abstracts_file` switches abstract loading to the named `.idfa` or legacy
JSON file. It can be used without `api_token_name` for browsing only.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Setup wizard reports authentication failure | Confirm the source’s token entry exists in Settings, the secret is in the OS keyring, and the Indico account has access to the event. |
| Event cannot be found | Verify the base URL and numeric event ID from the Indico URL. |
| Abstracts are missing or old | Confirm the active source. For live data, refresh the cache; for a file source, obtain an updated export. |
| File-based abstracts fail to load | Use an accessible `.idfa` or legacy JSON file. Replace altered `.idfa` files with a fresh export; check that the server and event match. |
| Linux AppImage opens a blank window or crashes | Try the latest release and the appropriate GTK build. For tarballs, install the required system GTK and WebKitGTK packages. |
| Registrations cannot be loaded or marked paid | The token's account must manage the event's registrations; large forms can take up to two minutes to export. |
| Cvent match unavailable | Check the **Cvent Event** code, that the token's Username is the Cvent client ID and its Base URL the Cvent API, and the client's read permissions. |
| Review submission is unavailable | Check the token’s **Everything (all methods)** scope, reviewer assignment, event match, network access, and that the abstract is still Submitted. Check the vote cap and export policy for disabled choices. |
| Assistant cannot connect | Check the active LLM model profile, endpoint, model ID, token entry, and your network access. |
| Import cannot be decrypted | Use the original backup password; IDF cannot recover a forgotten encryption password. |

## License

IndicoDataFusion is released under the [MIT License](LICENSE).
