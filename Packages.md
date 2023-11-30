# Packages for Linux and BSD

<a href="https://repology.org/project/rifiuti2/versions">
    <img src="https://repology.org/badge/vertical-allrepos/rifiuti2.svg" align="left" alt="Packaging status"/>
</a>

## FreeBSD

Official [FreeBSD port][fbsd] is available since 8.4.

[fbsd]: https://www.freebsd.org/cgi/ports.cgi?query=rifiuti2

## Linux (DEB)

DEB packages available officially on [Debian][deb] and [Ubuntu][ub],
hence also available on derivatives focusing on information security:

  - [Kali Linux][kali]
  - BackBox Linux

[deb]: https://packages.debian.org/search?keywords=rifiuti2
[ub]: http://packages.ubuntu.com/search?keywords=rifiuti2
[kali]: https://pkg.kali.org/pkg/rifiuti2

## Linux (RPM)

[Linux Forensics Tools Repository (LiFTeR)][lifter] is the earliest
to provide 3rd party RPM package, which can be used on Fedora
and Red Hat Enterprise Linux. Later Fedora incorporated `rifiuti2`
[since Fedora 29][fedora], and the same goes for Extra Package
Repository for Enterprise (`epel8`). These packages can be used on
corresponding derivative distro as well, such as Rocky Linux and
now-defunct CentOS.

On non-Redhat lineage, ALT Linux also provides `rifiuti2`
[since version 10][alt].

[lifter]: https://forensics.cert.org/ByPackage/rifiuti2.html
[fedora]: https://packages.fedoraproject.org/pkgs/rifiuti2/rifiuti2/
[alt]: https://altlinux.pkgs.org/p10/autoimports-x86_64/rifiuti2-0.7.0-alt2_5.x86_64.rpm.html

## Linux (Other)

- [ArchStrike (formerly ArchAssault)][strike], a penetration testing
  derivative, has it packaged since late 2014
- [AUR (Arch User Repository)][aur] incorporated this utility on 2019,
  thus should be available to all other Arch derivatives
- [BlackArchLinux][blarch], another pen test distro, includes `rifiuti2`
  into default distribution

There are many more packages for lesser distros, one can click on
the Packaging Status badge for further info.

[strike]: https://archstrike.org/packages/rifiuti2
[blarch]: https://www.blackarch.org/forensic.html
[aur]: https://aur.archlinux.org/packages/rifiuti2


<br clear="left"/>


# Packages for Windows

Windows binaries are officially provided [on Github release page][rel].

[rel]: https://github.com/abelcheung/rifiuti2/releases/

For various technical reasons, users of very ancient Windows
platforms may not be able to use latest `rifiuti2` on their OS.
For following versions, get their corresponding `rifiuti2`
version:

| supported Windows  |  `rifiuti2` version  | `glib` library |   via    |
| ------------------ | :------------------: | :------------: | -------- |
| XP, Server 2003    |   [0.6.1][rel_061]   |      2.44      | -        |
| Vista, Server 2008 |   [0.7.0][rel_070]   |      2.60      | AppVeyor |
| 7, Server 2008 R2  | [latest][rel_latest] |     2.78.1     | GitHub   |

[rel_061]: https://github.com/abelcheung/rifiuti2/releases/tag/0.6.1
[rel_070]: https://github.com/abelcheung/rifiuti2/releases/tag/0.7.0
[rel_latest]: https://github.com/abelcheung/rifiuti2/releases/latest
