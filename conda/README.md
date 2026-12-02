# OSV-Scalibr: Conda environment.yml Extractor

This directory contains the test Docker setup for OSV-Scalibr's `python/condaenv`
extractor plugin. `environment.yml` is the declarative format Conda uses to
share and recreate an environment, and it is committed next to the source code
in repositories, container build contexts and CI configs.

## Overview

The `python/condaenv` extractor reads the `dependencies:` section of
`environment.yml` and `environment.yaml` files. It covers Conda match specs
including the channel prefix (`conda-forge::jinja2=2.11.2`), the build string
(`numpy=1.21.0=py39hdbf815f_0`) and the space separated form
(`pillow 9.0.0 py310h5f1b942_0`), as well as the requirements of the nested
`pip:` subsection including extras and environment markers
(`celery[redis]==5.2.7`).

Only dependencies that pin a single version are reported. A range such as
`scipy>=1.9.0`, or the wildcard `numpy=1.26.*` that means the same thing,
doesn't identify the version that ends up installed, so reporting one of its
bounds as the version would be a guess. pip options, direct references and VCS
requirements are skipped for the same reason.

This is distinct from `python/condameta`, which reads the `conda-meta/*.json`
files of an installed environment and therefore reports nothing until the
environment has actually been created. The image below demonstrates that
difference: the manifests are present, nothing has been installed from them,
and only `python/condaenv` reports inventory.

Packages are reported with the PyPI PURL type, the same mapping
`python/condameta` uses, because OSV defines no Conda ecosystem.

## Test Data Contents

The image ships four manifests at the kind of paths they occupy in the real
world. They are static files, so the build is offline and deterministic.

| Path in image                            | Represents                      | Packages reported |
| ---------------------------------------- | ------------------------------- | ----------------- |
| `/srv/ml-research/environment.yml`       | data science project checkout   | 11                |
| `/srv/rnaseq-pipeline/environment.yaml`  | Bioconda pipeline, `.yaml` name | 7                 |
| `/srv/webapp/build-context/environment.yml` | container build context      | 6                 |
| `/srv/unpinned-project/environment.yml`  | ranges and wildcards only       | 0                 |

The last one is deliberate. Every dependency in it is a range, a wildcard, a
compound specifier or a pip option, so a correct extractor reports nothing for
it. It is there to show the extractor does not invent versions.

## Setup Instructions

### Build the Docker Image

```bash
cd security-testbeds/conda
docker build -t conda-env-test .
```

The base image is pinned by digest so the testbed stays reproducible.

### Run the Container

```bash
docker run -it --rm -v $(pwd):/app conda-env-test
```

This will:
- Start an interactive bash session
- Mount the current directory as `/app` inside the container
- Allow you to place the `scalibr` binary in `/app` and run tests

### Running OSV-Scalibr (inside container)

1) Build or copy the `scalibr` binary to the current directory
2) Inside the container, run:

```bash
./scalibr --extractors=python/condaenv --root=/ --result=condaenv_output.textproto
```

Expected result:

```
Found 24 software packages, 0 security findings
```

For the contrast with the installed-metadata extractor, run:

```bash
./scalibr --extractors=python/condameta --root=/ --result=condameta_output.textproto
```

Expected result, because nothing has been installed from the manifests:

```
Found 0 software packages, 0 security findings
```

### Extracting Test Data to Host

If you want to run the extractor outside the container:

```bash
docker run --rm -v $(pwd)/extracted_testdata:/output conda-env-test cp -r /srv /output/
```

Then on your host:

```bash
./scalibr --extractors=python/condaenv --root=$(pwd)/extracted_testdata --result=condaenv_output.textproto
```

## Vulnerability Matching

The 24 reported packages cover 22 unique PURLs. Queried against
`https://api.osv.dev/v1/query`, 18 of those 22 match at least one advisory,
for 516 advisory records in total (282 GHSA and 234 PYSEC, which overlap
through aliases) resolving to 303 unique CVEs. The heaviest are
`pkg:pypi/tensorflow@2.10.0`, `pkg:pypi/pillow@9.0.0`, `pkg:pypi/django@3.2.0`
and `pkg:pypi/torch@1.13.0`.

To reproduce for a single package:

```bash
curl -s -X POST https://api.osv.dev/v1/query \
  -d '{"package": {"purl": "pkg:pypi/pillow@9.0.0"}}' | head
```
