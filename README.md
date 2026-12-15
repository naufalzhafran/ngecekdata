# ngecekdata

**ngecekdata** is a SQL editor and database manager for Mac, Windows and Linux.

> ngecekdata is an independent, community fork of
> [Beekeeper Studio](https://github.com/beekeeper-studio/beekeeper-studio)
> Community Edition. It is **not** affiliated with or endorsed by
> Beekeeper Studio, Inc. "Beekeeper Studio" and its logos are trademarks
> of Beekeeper Studio, Inc. and are used here only to credit the original
> project.

## What's different from Beekeeper Studio

- Renamed to ngecekdata, with its own app ID, data folder and update channel,
  so it can be installed next to Beekeeper Studio without the two sharing
  settings or updating over each other.
- Linux `.deb` and `.rpm` packages no longer add Beekeeper Studio's package
  repository to your system.

Everything else follows upstream. The fork is kept in sync with
[beekeeper-studio/beekeeper-studio](https://github.com/beekeeper-studio/beekeeper-studio).

## Running it locally

We use [mise](https://mise.jdx.dev/) to manage tool versions.

```bash
git clone https://github.com/naufalzhafran/ngecekdata.git
cd ngecekdata/

mise install   # installs the right Node and pnpm versions
pnpm install   # installs dependencies

pnpm run bks:dev   # starts the app
```

All app code lives in `apps/studio`. See upstream's
[README](https://github.com/beekeeper-studio/beekeeper-studio#readme) and
[docs](https://docs.beekeeperstudio.io) for more detail on the codebase.

## Staying in sync with upstream

```bash
git remote add upstream https://github.com/beekeeper-studio/beekeeper-studio.git   # once
git fetch upstream
git merge upstream/master
```

## License

ngecekdata is licensed under the **GNU General Public License v3**, the same
license as Beekeeper Studio Community Edition. See [LICENSE.md](./LICENSE.md).

- Original work: Copyright (C) 2020-present Beekeeper Studio, Inc.
- Modifications: Copyright (C) 2026-present ngecekdata contributors.

**Commercial code:** files in `apps/studio/src-commercial` are *not* GPL. They
are under Beekeeper Studio's commercial license (see
[LICENSE-COMMERCIAL.md](./LICENSE-COMMERCIAL.md)) and must not be
redistributed as part of ngecekdata.

Third party assets bundled with the app, such as the database icons, are
credited in [ATTRIBUTIONS.md](./ATTRIBUTIONS.md).

## Thanks

ngecekdata is built on the work of the
[Beekeeper Studio](https://github.com/beekeeper-studio/beekeeper-studio) team
and contributors. Thank you!

Beekeeper Studio itself started as a fork of
[Sqlectron-core](https://github.com/sqlectron/sqlectron-core), the core
database libraries from the [Sqlectron project](https://github.com/sqlectron/sqlectron-gui).
Its original license is included here:

```
Copyright (c) 2015 The SQLECTRON Team

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
'Software'), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED 'AS IS', WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```
