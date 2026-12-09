# Zabbix Templates

Monitoring templates for infrastructure, storage, network devices, servers,
and applications.

Monitor **Veeam Service Provider Console (VSPC)** and **Veeam Cloud Connect (VCC)**
in Zabbix 7.0 LTS. [Veeam VSPC and Cloud Connect monitoring template](templates/veeam/vspc/template_veeam_vspc/7.0/)

Each integration follows the Zabbix community directory convention: a
`template_` directory, a folder for each supported Zabbix major version, and an
importable YAML export whose name starts with `template_`. Each version folder
contains the template, its README, and an optional `files/` folder for scripts
and other supporting files.

## Template catalog

| Template | Category | Method | Minimum Zabbix | Version |
|---|---|---|---:|---:|
| [Seagate Exos X 4005/4006 Storage](templates/storage/template_seagate_exos_x_4005_4006/7.0/) | Storage | HTTP/JSON API | 7.0 | 1.1.2 |
| [Veeam Service Provider Console (VSPC) and Veeam Cloud Connect (VCC)](templates/veeam/vspc/template_veeam_vspc/7.0/) | Backup | REST API / Zabbix sender | 7.0 | 1.1.1 |

## Veeam backup monitoring

The VSPC template discovers service provider companies and Cloud Connect tenants
and monitors backup jobs, backup coverage, restore point age, retention, quotas,
and Veeam license usage. The package includes an importable Zabbix template,
a Python collector, and deployment instructions.

## Repository layout

```text
templates/
└── <category>/
    └── template_<template_name>/
        └── <zabbix-version>/
            ├── README.md
            ├── template_<template_name>.yaml
            └── files/                     # Optional supporting files
```

Every template directory is self-contained. Read its `README.md` before
importing the template, because requirements, credentials, macros, and supported
hardware vary by integration.

## Versioning

Templates are versioned independently. GitHub Releases belong to this
repository, but each release represents one template. Tags and release names
include the template name to avoid ambiguity:

```text
seagate-exos-x-4005-4006-v1.1.2
```

The importable YAML is attached to its GitHub Release with a versioned filename.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the directory convention and
validation requirements.

Stable templates may also be submitted unchanged to the
[Zabbix community templates repository](https://github.com/zabbix/community-templates).
This repository remains the development source and retains template-scoped Git
history and releases.

## License

This repository is licensed under the [MIT License](LICENSE), matching the
license required for Zabbix community template contributions.
