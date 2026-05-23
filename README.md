# Automax Wiki Bootstrap

This directory contains GitHub Wiki pages for `marcofortina/automax`.

These files are meant to be copied into the separate wiki repository, not committed to the main Automax source repository.

## Usage

Enable the wiki in GitHub if needed, then clone it:

```bash
git clone git@github.com:marcofortina/automax.wiki.git
```

Copy the files from this package into the wiki checkout:

```bash
unzip -o automax-wiki-bootstrap.zip -d /tmp/automax-wiki-bootstrap
cp /tmp/automax-wiki-bootstrap/*.md automax.wiki/
cd automax.wiki
```

Commit and push:

```bash
git status
git add .
git status
git commit -m "bootstrap Automax project wiki"
git push
```

If the wiki repository cannot be cloned yet, create the first page from the GitHub UI, then clone again.
