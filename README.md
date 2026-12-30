vmichel95.gradle
=========
![Build Status](https://github.com/andrewrothstein/ansible-gradle/actions/workflows/build.yml/badge.svg)


Install [gradle](https://gradle.org/)

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.gradle
  src: https://github.com/andrewrothstein/ansible-gradle.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-gradle/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.gradle
```

Either way, the roles this one depends on are installed from git at the commits pinned in [meta/requirements.yml](meta/requirements.yml).

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

> Note: If gradle_installer is toggled between Homebrew (brew) and archived binary (bin) mode, please make sure the executable is re-linked if you want to leverage the Homebrew version: `brew unlink gradle && brew link gradle`

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - andrewrothstein.gradle
```

License
-------

MIT

Author Information
------------------

Victor Michel <victormichel95@gmail.com>
Andrew Rothstein <andrew.rothstein@gmail.com>
