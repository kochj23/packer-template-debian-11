# Contributing

Thanks for your interest in improving this project! Contributions of all kinds
are welcome — bug reports, ideas, documentation, and code.

- **Have an idea or found a bug?** Open an [issue](https://github.com/jacaudi/packer-template-debian-11/issues).
- **Want to change the code?** Fork the repository, make your change on a branch,
  and open a pull request.

## Prerequisites

To work on and test this template you'll need:

- [Packer](https://www.packer.io/downloads) 1.8.0+
- [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/index.html)
  (the build provisions the VM with an Ansible playbook)
- Access to a [Proxmox VE](https://www.proxmox.com/en/proxmox-ve) 7.3+ host if you
  want to run a full `packer build`

Install the required Packer plugins once after cloning:

```sh
packer init .
```

## Before you open a pull request

Please make sure the following pass locally. These are the same checks that run
in CI (see [`.github/workflows/ci.yml`](.github/workflows/ci.yml)), so running
them first saves a round trip.

1. **Format** — all HCL must be canonically formatted:

   ```sh
   packer fmt -recursive .        # formats files in place
   packer fmt -check -recursive . # verifies, non-zero exit if changes are needed
   ```

2. **Validate** — the template must validate. Three variables have no default
   (`vmid`, `storage_pool`, `iso_storage_pool`), so supply placeholder values.
   `packer validate` runs offline and does not contact Proxmox:

   ```sh
   PKR_VAR_vmid=9000 \
   PKR_VAR_storage_pool=local-lvm \
   PKR_VAR_iso_storage_pool=local \
   packer validate .
   ```

If you change anything under `ansible/`, please also make sure your playbook and
task YAML are lint-clean (for example with `ansible-lint`).

## Testing a full build

`fmt` and `validate` catch most mistakes, but changes that affect the actual
image should be verified with a real build against a Proxmox host.

1. Copy the sample variable files and fill in your environment:

   ```sh
   cp vars.pkrvars.hcl.sample vars.pkrvars.hcl
   # edit vars.pkrvars.hcl and vars/debian_11.pkrvars.hcl with your Proxmox
   # host, node, storage pools, template ID, and API credentials
   ```

2. Run the build:

   ```sh
   packer build \
     -var-file vars/debian_11.pkrvars.hcl \
     -var-file vars.pkrvars.hcl \
     .
   ```

**Never commit a `.pkrvars.hcl` file containing real credentials.** Only the
`.sample` file (with placeholder values) belongs in git.

## Pull request guidelines

- Keep each pull request focused on a single change.
- Update the [README](README.md) when your change affects usage or behavior.
- Use clear, descriptive commit messages.

## License

By contributing, you agree that your contributions will be licensed under the
[MIT License](LICENSE) that covers this project.
