# Limavel 🍋‍🟩

A tool for creating and provisioning virtualized development environments for Laravel on macOS.


This tool may serve also as [Laravel Homestead](https://laravel.com/docs/13.x/homestead) replacement.

## Motivation

Laravel offers a great development environment based on containers for macOS with [Laravel Herd](https://herd.laravel.com/); however, some developers require a development environment that must be close to the production one, or simply need extra customization and security. Limavel offers the possibility of using virtualized development environments like [Laravel Homestead](https://laravel.com/docs/13.x/homestead) but without using Vagrant and commercial virtualization software.

## Installation

```bash
curl -o- https://raw.githubusercontent.com/Limavel/installer/refs/heads/master/install.sh | bash
```

or using cargo:

```bash
cargo install limavel
```

## How it works

Limavel uses [Lima](https://lima-vm.io/) with the native [Apple Virtualization Framework](https://developer.apple.com/documentation/virtualization) and [Ansible](https://ansible.com) under the hood. It helps to create, edit, and provision virtual machines in macOS that are oriented to web development and especially to Laravel app development.

In order to use Limavel, you need to previously install [Lima 2.x](https://formulae.brew.sh/formula/lima).

### Getting started

To use Limavel, follow the steps below:
1. Initialize configuration: ```limavel init```
2. Edit the configuration file (limavel.yaml)
3. Start the virtual machine: ```limavel start```

After the first start, Limavel will create a new virtual machine and run the provisioning process.


### Provisioning

You can run ```limavel provision``` for applying changes to the virtual machine and software installation or/and configurations.

The provisioning process is based on Ansible playbooks.

### Provision customization

Limavel was developed for using Debian Trixie as base distribution; however, it's possible to customize the bootstrap scripts and playbooks to use other distributions.

To publish the OS bootstrap and Ansible playbook files in your filesystem, you can run ```limavel publish```. Feel free to modify these files for custom needs.

See the following provisions:
- [Debian Trixie](https://github.com/Limavel/provision-debian-13-4) (Default used by Limavel)
- [Ubuntu Server Noble](https://github.com/Limavel/provision-ubuntu-24-04)
- [Rocky 10](https://github.com/Limavel/provision-rocky-10) (Under testing)

The provisions located into the limavel project are oriented to Laravel development; however, you are free to create your own provisions for different purposes or/and development stacks.

### Virtual Machine Configuration

Edit the ```limavel.yaml``` file to customize the virtual machine configuration such as memory, CPU, and file mapping, and run ```limavel edit``` to apply the changes.


### SSH Access

With the ```limavel ssh``` command you can access the virtual machine using SSH. The default system user is ```limavel``` and the password is ```secret```.


## Commands list

| Command           | Description                                    |
|-------------------|------------------------------------------------|
| ```init```        | Initialize the configuration file              |
| ```edit```        | Change virtual machine configuration           |
| ```provision```   | Run the provisioning process                   |
| ```publish```     | Publish the OS bootstrap and Ansible playbooks |
| ```start```       | Start the virtual machine                      |
| ```stop```        | Stop the virtual machine                       |
| ```restart```     | Restart the virtual machine                    |
| ```status```      | Check the status of the virtual machine        |
| ```ssh```         | Access the virtual machine using SSH           |
| ```ssh-details``` | Show the SSH connection instructions           |


## Management architecture

Limavel will take care of the virtual machine management, provisioning, and hosts configuration.

```
┌───────────────┐     Hosts     ┌─────────────────┐  Provision
│               │   management  │                 │  management
│  /etc/hosts   │◀──────────────│     Limavel     │◀─────────────┐    ┌──────────────────────┐
│               │               │                 │              │    │       Guest VM       │
└───────────────┘               └─────────────────┘              │    │                      │
                                         │                       │    │  ┌─────────────────┐ │
                                   VM management                 └────┼─▶│     Ansible     │ │
                                         │                       ┌───▶│  └─────────────────┘ │
                                         │                       │    │                      │
                                         ▼                       │    │                      │
                             ┌───────────────────────┐           │    │                      │
                             │        Lima-vm        │           │    │                      │
                             │                       │───────────┘    └──────────────────────┘
                             │  ┌─────────────────┐  │
                             │  │      Apple      │  │
                             │  │ Virtualization  │  │
                             │  │    Framework    │  │
                             │  └─────────────────┘  │
                             └───────────────────────┘
```


## FAQ

- How can I access to the host from any guest machine?
The host `host.lima.internal` points to the host ip.

- Can I run multiple virtual machines at the same time?
Yes.

- Why sometimes the guest IP changes?
The guest ip is assigned by the virtualization framework, and it can change everytime that a virtual machine boots, but it's possible to get the guest ip running the `limavel status` command.

- Can I use Apache or FrankenPHP instead of Nginx?
Yes, set `webserver` in the configuration file to `nginx`, `apache`, `frankenphp` (classic mode), `frankenphp_worker` (worker mode) or `none` (no webserver) and run `limavel provision`. FrankenPHP serves all sites with one PHP version, and worker mode requires [Laravel Octane](https://laravel.com/docs/octane) in the project. After editing code on macOS, run `reload-workers` inside the virtual machine to restart the workers.

- Do file watchers like Vite see the changes made on macOS?
Yes, with Lima 2.1 or newer, as long as your editor saves files in place. Editors that save through a temporary file (like PhpStorm's "safe write") are not detected.

- Can I use Limavel with non-Laravel projects?
Yes, despite that Limavel is oriented to Laravel development, you can use it with any project. You can customize the Ansible playbooks to install the software you need.
