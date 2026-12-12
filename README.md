# Manga Happiness extensions

The published catalog of [Manga Happiness](https://github.com/manga-happiness/manga-happiness) sources. It holds only the generated `index.json`, the packages under `releases/` and `publication.json`, all written by the publish workflow of [manga-happiness/extensions-source](https://github.com/manga-happiness/extensions-source).

## Add it to Manga Happiness

In Manga Happiness, open **Sources → Repositories** and add this index, with no headers:

```text
https://raw.githubusercontent.com/manga-happiness/extensions/master/index.json
```

Then install the sources you want, one at a time. Nothing is installed automatically.

## Contributing

Do not open issues or pull requests here: every file is generated. Changes to sources go to [manga-happiness/extensions-source](https://github.com/manga-happiness/extensions-source).

A published package never changes its bytes. A package that leaves the index stays at its path for 30 days, so an instance with an older index can still install it.

## Licenses

This repository's own files are MIT ([LICENSE](LICENSE)). Each package carries its own license and notices: most sources adapt [Keiyoushi extensions-source](https://github.com/keiyoushi/extensions-source) under Apache-2.0, and their packages include the Apache-2.0 notices, the port notes and the license texts they cite. Check the files inside a package for its terms.
