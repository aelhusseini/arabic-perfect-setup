# Arabic Perfect Setup

Files for an Arabic Nuvio setup built on the numb3rs Streaming Perfect Setup.
None of them hold API keys, debrid keys, addon links or account details; those
stay in your own AIOStreams, AIOMetadata and Nuvio configurations.

## Files

| File | Use it in | Link |
|---|---|---|
| `templates/AIOStreams-Arabic-Edition.json` | AIOStreams: **Templates → Import**, paste the link, **Go** | `https://raw.githubusercontent.com/aelhusseini/arabic-perfect-setup/main/templates/AIOStreams-Arabic-Edition.json` |
| `aiometadata/AIOMetadata-Arabic.json` | AIOMetadata: **Configuration → Import**, then **Save Configuration** (your keys stay) | `https://raw.githubusercontent.com/aelhusseini/arabic-perfect-setup/main/aiometadata/AIOMetadata-Arabic.json` |
| `collections/Nuvio-Arabic-Simple.json` | Nuvio: **Settings → Layout → Collections → Import** (or by link on Google TV) | `https://raw.githubusercontent.com/aelhusseini/arabic-perfect-setup/main/collections/Nuvio-Arabic-Simple.json` |

Import the AIOStreams template by link (not from a file) so AIOStreams
remembers where to check for updates. AIOMetadata imports from a file: open
`aiometadata/AIOMetadata-Arabic.json` on GitHub, choose **Download raw file**,
and import the downloaded file.

## Aradeb and several debrid services

Aradeb 2.1 supports several debrid services in one configuration, so the
template takes a single Aradeb link. In the first step of Aradeb's configure
page, enable each service, add its key, and drag the services into the same
order as **Services** in AIOStreams. Save, then paste the **Full manifest URL**
into **Aradeb Manifest URL**. That link can play through your debrid accounts,
so keep it private.

Aradeb returns one result for all services, labelled for example
`⚡ TB • ⏳ AD • PM` (ready on TorBox only). AIOStreams counts that as uncached,
so the template keeps Aradeb's label and puts Aradeb first for Arabic titles.
For foreign titles, Aradeb results come after the other ready results and before
the ones that are not ready.

Turkish series need Aradeb's own metadata, placed above other metadata addons
such as AIOMetadata. This setup keeps that metadata off, so for Turkish series
install Aradeb separately as well, with Enhanced metadata on.

Coming from the version with three Aradeb links: add the other services to your
main Aradeb configuration before applying the template update, because the
second and third link fields are gone.

## How the AIOStreams template stays current

- Every day at 03:17 UTC the workflow downloads numb3rs' current template,
  reapplies the Arabic layer with `scripts/build_aiostreams.py`, and commits
  only when something changed.
- A change gets a date-based version (for example `2026.1122.1838`) and a
  changelog line, which is what makes AIOStreams show the update prompt.
- Editing `scripts/build_aiostreams.py` triggers a rebuild too. To rebuild by
  hand, open **Actions → Rebuild Arabic template → Run workflow**.

TamTaro's filters and Vidhin's regexes are synced by AIOStreams itself and
never need a rebuild.

## The other two files

`AIOMetadata-Arabic.json` holds AI search (Gemini, with web search) and the 273
TMDB catalogs behind the Arabic rows, with Home rows, watch tracking and
unreleased titles off. `Nuvio-Arabic-Simple.json` puts those catalogs on Nuvio's
Home as two rows, عربي and حسب البلد. Both are updated by hand; the commit
history shows every change.
