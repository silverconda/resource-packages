# resource-packages

Offline resource bundles distributed as GitHub Release assets.

* Large files are split into verified chunks (`<group>-<file>-<chunk>.part`, max 1900 MiB).
* Download and reconstruct with `download.bat` / `download.py` from the release
  (Python 3.11+, standard library only, no account required).
* `MANIFEST.sha256` in this repository is the independent checksum of the
  release's `manifest.json`.
* All redistributed files keep their upstream licenses; see `NOTICE.txt` in the
  release and the `licenses/` folders it installs.
