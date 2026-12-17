<div align="center">

# asdf-forgit [![Build](https://github.com/pratyay360/asdf-forgit/actions/workflows/build.yml/badge.svg)](https://github.com/pratyay360/asdf-forgit/actions/workflows/build.yml) [![Lint](https://github.com/pratyay360/asdf-forgit/actions/workflows/lint.yml/badge.svg)](https://github.com/pratyay360/asdf-forgit/actions/workflows/lint.yml)

[forgit](https://pratyay360.github.io/guides/forgit/) plugin for the [asdf version manager](https://asdf-vm.com).

</div>

# Contents

- [Dependencies](#dependencies)
- [Install](#install)
- [Contributing](#contributing)
- [License](#license)

# Dependencies

**TODO: adapt this section**

- `bash`, `curl`, `tar`, and [POSIX utilities](https://pubs.opengroup.org/onlinepubs/9699919799/idx/utilities.html).
- `SOME_ENV_VAR`: set this environment variable in your shell config to load the correct version of tool x.

# Install

Plugin:

```shell
asdf plugin add forgit
# or
asdf plugin add forgit https://github.com/pratyay360/asdf-forgit.git
```

forgit:

```shell
# Show all installable versions
asdf list-all forgit

# Install specific version
asdf install forgit latest

# Set a version globally (on your ~/.tool-versions file)
asdf global forgit latest

# Now forgit commands are available
forgit --help
```

Check [asdf](https://github.com/asdf-vm/asdf) readme for more instructions on how to
install & manage versions.

# Contributing

Contributions of any kind welcome! See the [contributing guide](contributing.md).

[Thanks goes to these contributors](https://github.com/pratyay360/asdf-forgit/graphs/contributors)!

# License

See [LICENSE](LICENSE) © [PRATYAY MUSTAFI](https://github.com/pratyay360/)
