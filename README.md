# Link-ML-Tutorial-2025

This "LinkML project" includes a standard repository structure and `Makefile` necessary to allow faster schema build and test iterations, helping novice and experienced users focus on LinkML productivity.

This is the Link ML tutorial 2024

## Website

[https://tl2cmg.github.io/Link-ML-Tutorial-2025](https://tl2cmg.github.io/Link-ML-Tutorial-2025)

## Repository Structure

* [examples/](examples/) - example data
* [project/](project/) - project files (do not edit these)
* [src/](src/) - source files (edit these)
  * [link_ml_tutorial_2025](src/link_ml_tutorial_2025)
    * [schema](src/link_ml_tutorial_2025/schema) -- LinkML schema
      (edit this)
    * [datamodel](src/link_ml_tutorial_2025/datamodel) -- generated
      Python datamodel
* [tests/](tests/) - Python tests

## Developer Documentation

<details>
To run commands you may use good old make or the command runner [just](https://github.com/casey/just/) which is a better choice on Windows.
Use the `make` command or `duty` commands to generate project artefacts:
* `make help` or `just --list`: list all pre-defined tasks
* `make all` or `just all`: make everything
* `make deploy` or `just deploy`: deploys site
</details>

## Credits

This project was made with
[linkml-project-cookiecutter](https://github.com/linkml/linkml-project-cookiecutter).
