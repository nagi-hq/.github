# Contributing

Open an issue before a large change, so nobody does work that can't be used. Small fixes can go straight to a pull request.

| Repository | Good to know |
|---|---|
| [nagi-theme](https://github.com/nagi-hq/nagi-theme) | Ports are generated. Edit the `.tmpl` file, run `python3 build.py`, and commit the results. Run the tests with `python3 -m unittest`. |
| [nagi](https://github.com/nagi-hq/nagi) | `./install.sh --dry-run` shows what would be installed. Scripts have to pass ShellCheck. |
| [nagi-iso](https://github.com/nagi-hq/nagi-iso) | The README explains how to build and test the ISO locally. Say which tests you ran. |

Keep each pull request to one change, and say what you tested it on. Colors, names and wording follow the [brand guide](https://github.com/nagi-hq/nagi-theme/blob/main/BRAND.md).

Your contribution is published under the repository's MIT license.
