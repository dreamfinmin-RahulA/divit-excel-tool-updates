# Divit Office updates

This repository is read by the Divit add-ins (Excel, Word, PowerPoint) to find new versions.
It must stay **public**, otherwise the add-ins cannot read it.

* `latest.txt` - versions, what is new, and where the files are. Feed address used by the add-ins:
  https://raw.githubusercontent.com/dreamfinmin-RahulA/divit-excel-tool-updates/main/latest.txt
* `files/` - the add-ins, and `Divit_Office_Kit.zip` (installer + add-ins + manuals) to give to people.

## Publish a new version

1. Build the add-ins and run `python tools/make_release.py` in the Divit Excel Toolkit project
   (or ask Claude to do it). It refreshes this folder (`Divit Excel Toolkit\release`).
2. In GitHub Desktop choose the repository **divit-excel-tool-updates**, commit ("Release ...") and **Push origin**.

Within a day every installed add-in shows "A new version is ready" (Help > Check for Updates shows it at once).
