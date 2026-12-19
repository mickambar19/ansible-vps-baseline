# Ansible VPS baseline

Turn a fresh, cheap VPS into a hardened server in a few commands, and grow it into a
k3s cluster when your project needs it.

## Why

Side projects and MVPs collect monthly bills fast: hosting, databases, and other
managed services. One inexpensive VPS can run all of it. Doing that safely, though,
means a lot of manual setup that is easy to get wrong.

This repo makes that setup **reproducible and idempotent**. Running it a second time
changes nothing. You can rebuild a server or add another one from the same config,
and when your idea outgrows one machine you can add nodes or move to a cloud provider
without starting over.

## Usage

1. Copy the examples and fill them in:

   ```bash
   cp inventory/hosts.yml.example inventory/hosts.yml
   cp inventory/group_vars/all/vars.example.yml inventory/group_vars/all/vars.yml
   ```

2. **Trust the server's host key before the first run.** Ansible cannot answer SSH's
   "authenticity of host can't be established" prompt, so a server missing from
   `known_hosts` fails with `Host key verification failed`. Connect once by hand as root on
   port 22 with the key your provider installed:

   ```bash
   ssh -i ~/.ssh/root-key root@<node IP>
   ```

   SSH prints the fingerprint, along with `This key is not known by any other names`.
   Compare the fingerprint with the one in your provider's panel (usually under the server's
   details or console), answer `yes` only if they match, then exit.

3. Install the pinned Ansible collections:

   ```bash
   uv run ansible-galaxy collection install -r requirements.yml
   ```

4. Run the handover:

   ```bash
   uv run ansible-playbook playbooks/bootstrap.yml
   ```

The same step applies whenever you connect to the host on a new port or as a new user,
such as the admin user on the custom SSH port. When it is needed, the playbook's failure
message prints the exact `ssh` command to run.

## Cleanup (development and testing only)

To undo the handover and bootstrap the same host again, run the `cleanup` tag. It connects
as root on port 22 with `root_private_key_path`, then deletes the admin sudoers file and the
admin user with its home directory (including its authorized key). It never runs without
the tag

```bash
uv run ansible-playbook playbooks/bootstrap.yml --tags cleanup
```

Do not use it on a server you care about: once the admin user is gone, only root can log in

## Development

Lint runs in two places: locally as a pre-commit hook, and in CI on every pull request.

```bash
uv sync
uv run ansible-galaxy collection install -r requirements.yml
uv tool install pre-commit
pre-commit install
```

After that, `ansible-lint` runs on each commit that touches a YAML file. CI is the gate
that cannot be skipped.

## License

MIT
