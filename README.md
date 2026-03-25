# Role: ssh_git_copy

This role copies a private SSH key and configures SSH access for Git (specifically for GitHub) on a target machine. It is useful for enabling a user (e.g., `ansible` or `deploy`) to clone private repositories without interaction.

## Features

- Creates the destination `.ssh` directory if it does not exist.
- Copies the private key from the Ansible controller to the target.
- Configures the `~/.ssh/config` file to use this key specifically for `github.com`.

## Role Variables

The following variables are defined in `defaults/main.yml` and can be overridden:

| Variable                   | Description                                                   | Default Value               |
| -------------------------- | ------------------------------------------------------------- | --------------------------- |
| `ssh_git_copy_src_dir`     | Source directory containing the key on the controller (local) | `/home/admin/.ssh`          |
| `ssh_git_copy_dest_dir`    | Destination `.ssh` directory on the target (remote)           | `/home/ansible/.ssh`        |
| `ssh_git_copy_key_name`    | Name of the private key file to copy                          | `github.pem`                |
| `ssh_git_copy_config_file` | Full path to the SSH config file on the target                | `/home/ansible/.ssh/config` |

## Requirements

- The source SSH key (`ssh_git_copy_key_name`) must exist in `ssh_git_copy_src_dir` on the machine running the playbook.
- The target user must have write permissions in their home directory (or the role must be run with `become: true` if necessary).

## Example Playbook

```yaml
- hosts: servers
  become: true
  vars:
    # Example of overriding variables for another user
    ssh_git_copy_dest_dir: "/home/deploy/.ssh"
    ssh_git_copy_config_file: "/home/deploy/.ssh/config"
    ssh_git_copy_key_name: "id_rsa_deploy"
  roles:
    - ssh_git_copy
```
