[![Packaging status](https://repology.org/badge/vertical-allrepos/scriptisto.svg)](https://repology.org/project/scriptisto/versions)

### DEB package (Debian, Ubuntu, ...)

`scriptisto` was accepted into Debian Testing, so it may be available in your Debian or derivative simply via

```console
# apt-get install scriptisto
```

Otherwise download the latest package from [Releases](https://github.com/igor-petruk/scriptisto/releases/latest) and install it via

```console
# dpkg -i scriptisto_<version>.deb
```
### RPM package (Fedora, CentOS, openSUSE, RHEL, ...)

Download the latest package from [Releases](https://github.com/igor-petruk/scriptisto/releases/latest) and install it via

```console
# rpm -i scriptisto_<version>.rpm
```

### Homebrew or Linuxbrew

```console
$ brew install scriptisto
```

### Standalone binary for any Linux

Download a statically linked binary of the latest release - [scriptisto-x86_64-unknown-linux-musl.tar.bz2](https://github.com/igor-petruk/scriptisto/releases/download/latest/scriptisto-x86_64-unknown-linux-musl.tar.bz2). 

It was securely built on a public [Drone CI Server](https://cloud.drone.io/igor-petruk/scriptisto).

It only relies on the most basic Unix utilities like `bash` or `env`, so you should be able to use it on any Linux distribution.

### NetBSD

On NetBSD, a precompiled binary is available from the official repositories. To install it, simply run:

```shell
pkgin install scriptisto
```

### Crates.io

```shell
$ cargo install scriptisto
```

### Latest from Github:

```shell
$ git clone https://github.com/igor-petruk/scriptisto.git
$ cd scriptisto
$ cargo install --path .
```