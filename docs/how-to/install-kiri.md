---
myst:
  html_meta:
    description: How to install Kiri container runtime application and verify it's working properly.
---

# How to install Kiri

## Installation

Install Kiri with the official installation script.

```{terminal}
:user: author
:host: canonical
:dir: ~
:copy:

curl -fsSL https://runkiri.com/install.sh | bash
```

Add yourself to the Kiri group.

```{terminal}
:user: author
:host: canonical
:dir: ~
:copy: 

sudo kiri host-access $USER
```

## Check installation status

{guilabel}`Optional` Check that Kiri is running.

```{terminal}
:user: author
:host: canonical
:dir: ~
:copy:

systemctl status kiri
```

{guilabel}`Optional` Check Kiri status.

```{terminal}
:user: author
:host: canonical
:dir: ~
:copy:

kiri doctor
```

## Run a docker container with Kiri

```{terminal}
:user: author
:host: canonical
:dir: ~
:copy:

docker run --rm hello-world
```

Notice that `sudo` is not required.
