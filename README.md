# macchiato

[![License](https://img.shields.io/badge/license-EnduroSat%20Software%20License%20v1.0-blue.svg)](LICENSE)
[![Java](https://img.shields.io/badge/Java-17%2B-orange.svg)](https://adoptium.net/)

This repository publishes the release binaries and documentation of **macchiato**, the code generator for interfaces that use EnduroSat's Function Protocol (FP). It holds no source code.

## What macchiato is

macchiato reads interface definitions written in Franca IDL (FIDL) and the deployment files (FDEPL) which configure the generated output, and generates the boilerplate for the interface in C (generator `c-gen3`) and Python (generator `py-gen3`). The code it generates runs on top of the Function Protocol service in [endurosat/fp](https://github.com/endurosat/fp) and the CSP binder in [endurosat/fp_csp_binder](https://github.com/endurosat/fp_csp_binder).

## Install

Every release lists its files under Releases, with a `README.txt` that says what each one is for. Download what you need from there.

**The jar.** Install Java 17 or newer, then run:

```bash
java -jar macchiato-<version>.jar --help
```

**With pip.** Download `macchiato-<version>-py3-none-any.whl` and the `macchiato_jre` wheel for your platform (Linux x86_64 or Windows x86_64), then install both:

```bash
pip install ./macchiato-<version>-py3-none-any.whl ./macchiato_jre-<jre>-py3-none-<platform>.whl
```

The `macchiato_jre` wheel carries a Java runtime, so no separate Java install is needed.

macchiato is not published on PyPI: a package named `macchiato` there is an unrelated project. Always install from the wheels of a Release.

**Other platforms.** Install only the `macchiato` wheel and have Java 17 or newer on your PATH.

## First run

With a FIDL file and an FDEPL file that imports it, generate Gen3 Python code into a folder:

```bash
java -jar macchiato-<version>.jar --gen=py-gen3 --fdepl=led_control.fdepl --output=src-gen3-py
```

With the pip install, the command is `macchiato` and takes the same arguments:

```bash
macchiato --gen=py-gen3 --fdepl=led_control.fdepl --output=src-gen3-py
```

## Documentation

The user guide is the `macchiato_user_guide_<version>.zip` file of each release. Unzip it and open `macchiato_user_guide/index.html` in a browser. Where the guide installs macchiato with pip, it installs from the Release wheels with `--no-index`, because macchiato is not on PyPI.

## Licence

macchiato is licensed under the EnduroSat Software License v1.0, see [LICENSE](LICENSE). The notices and the software bill of materials of its third-party components are in the [licenses](licenses) folder.

## Support

Write to support@endurosat.com or use https://www.endurosat.com/contact/.
