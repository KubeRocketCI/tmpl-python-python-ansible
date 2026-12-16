# tmpl-python-ansible

KubeRocketCI template for an Ansible role.

It is a minimal role that prints a configurable greeting. Replace the task with your own and rename the role.

## Stack

| Component    | Version                                |
| ------------ | -------------------------------------- |
| ansible-core | 2.16 or newer (`min_ansible_version`)  |
| Lint         | `ansible-lint`, profile `production`   |
| Test         | `tests/test.yml` run against localhost |

## Layout

```
defaults/main.yml   variables users can override (hello_message)
vars/main.yml       internal variables
tasks/main.yml      role tasks
handlers/main.yml   handlers
meta/main.yml       Galaxy metadata (role name, namespace, platforms)
tests/              inventory and a test playbook
```

## Use the role

```yaml
- hosts: all
  roles:
    - role: hello
      vars:
        hello_message: Hello from my playbook
```

## Check locally

```bash
pip install ansible-core ansible-lint
mkdir -p /tmp/roles && ln -s "$PWD" /tmp/roles/hello
export ANSIBLE_ROLES_PATH=/tmp/roles
ansible-lint
ansible-playbook -i tests/inventory tests/test.yml
```

When you rename the role, update `role_name` in `meta/main.yml` and the role name in `tests/test.yml`.

## License

Apache License 2.0, see [LICENSE](LICENSE).
