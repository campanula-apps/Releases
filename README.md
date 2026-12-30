# Campanula releases

The finished Android apps of the Campanula family: one release holds every app,
plus `catalog.json`, the signed list the Hub app reads.

This repository holds no code. The source of each app lives in its own
repository under [campanula-apps](https://github.com/campanula-apps).

## Download

The newest version of each app always has the same address:

    https://github.com/campanula-apps/Releases/releases/latest/download/campanula-<app>.apk

for example `campanula-food.apk` or `campanula-hub.apk`. The easiest way is to
install **Hub** first: it shows every app, installs it and keeps it up to date.

## Check a download

Every app is signed with the same certificate. Its SHA-256 fingerprint:

    AC:E3:4E:91:C1:33:61:F6:D2:46:9D:33:ED:2F:E7:CB:FA:E9:9F:58:26:E5:64:9D:98:0A:1B:C6:BF:63:30:4A

Hub checks this for every file before Android gets it. By hand:
`apksigner verify --print-certs campanula-<app>.apk`.

## Privacy

Downloads come from GitHub (Microsoft), which sees the IP address of each
request.
