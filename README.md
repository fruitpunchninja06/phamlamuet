# Bot Virus runtime apt package

This directory contains the Debian package layout for the versioned runtime
used by the thin submitted `bot.py` entrypoint.

Build the package and flat apt repository from the repository root:

```sh
mkdir -p packaging/apt/dist
dpkg-deb --root-owner-group --build \
  packaging/apt/package \
  packaging/apt/dist/python3-lamvnu-bv-runtime_1.0.0_all.deb
cd packaging/apt/dist
dpkg-scanpackages . /dev/null > Packages
gzip -9cn Packages > Packages.gz
```

The generated repository is published from the `bv-apt` branch of
`fruitpunchninja06/phamlamuet`. Increment the Debian package version whenever
the packaged runtime changes, then pin the same version in the submission
Dockerfile.
