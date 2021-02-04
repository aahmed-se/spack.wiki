# This document describes using this custom spack fork to build pulsar/cpp client libs for a variety of python versions on osx.

## Step 1 - Clone the Repo

```$ git clone https://github.com/aahmed/spack.git```
```$ cd spack/bin```

## Step 2 - Customize compiler path
Add this override to  “~/.spack/packages.yaml”
`packages:`
  `apple-libuuid:`
    `buildable: false`
    `externals:`
    `# Apple bundles libuuid in libsystem_c version 1353.100.2,`
    `# although the version number used here isn't critical`
    `- spec: apple-libuuid@1353.100.2`
      `prefix: /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk`

## Step 3 - Build wheel files, eg:

`spack install libpulsar+python ^python@3.9.1`
`spack install libpulsar+python ^python@3.8.7`
`spack install libpulsar+python ^python@3.7.1`

Spack is a hermetic package manager it will build all dependencies from scratch.

