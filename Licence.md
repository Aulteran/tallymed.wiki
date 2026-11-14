# Licence

TallyMed's source is distributed under the **GNU Affero General Public License, version 3 only** (SPDX: `AGPL-3.0-only`). The full text is the [LICENSE file](https://github.com/Aulteran/tallymed/blob/dev/LICENSE) in the repository.

## What that means in practice

This is a plain-language summary, not legal advice.

- You may use, study, change and share TallyMed, including running it for your family.
- If you distribute it, you must pass on the same freedoms and the source.
- **The network clause:** if you modify TallyMed and let other people interact with it over a network, you must offer those users the corresponding source of the version you run. The AGPL treats network use like distribution.
- Running an unmodified copy for yourself needs no special steps, but it is good practice to keep the source link accurate.

## Corresponding source in the app

Set `TALLYMED_SOURCE_URL` to the corresponding source for the exact commit you run (for the unmodified project that is the repository, ideally at that commit's tag or hash). The private app displays a source and licence notice using it, and the public site links to the source. If you maintain a fork with changes, point the variable at your fork. See [Environment variables](Environment-Variables).

## Third-party software

Third-party packages keep their own licences. The bundled **Montserrat** font is under the SIL Open Font License 1.1 (the licence text is in `packages/brand/fonts/OFL.txt`). A dependency licence review is part of the [release process](Release-Process) and has not been recorded yet.

## Brand

The TallyMed name and Ledger + Cross logo are used for this project. The AGPL covers the code; if you fork and publish a modified service, use a distinct name to avoid confusion about what you are running.

## Contact

Questions about licensing: open an issue on the repository (without private data) or contact the maintainer through their GitHub profile.
