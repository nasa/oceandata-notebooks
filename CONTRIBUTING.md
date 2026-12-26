---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
kernelspec:
  name: bash
  display_name: Bash
  language: bash
---

# Maintainer's Guide

+++

We are glad to have your help maintaining the [Help Hub] for the [Ocean Biology Distributed Active Archive Center (OB.DAAC)][OB].
You should already be familiar with the [README](README.md).
This guide provides additional information on the structure of this repository and maintainer tasks.
Maintainers are responsible for:
1. ensuring the reproducible environment configuration is correct, and
2. publishing the notebooks to [GitHub Pages] as the [Help Hub].

> [!IMPORTANT]
>
> This guide is an executable MyST Markdown file: use right-click > "Open With" > "Notebook" to open,
> and select the `bash` kernel to run code cells on JupyterLab.

The contents of this repository relate to the sections of this guide as follows:

```shell
.
├── CONTRIBUTING.md          # (this document)
├── docs                     # -> GitHub Pages Website
├── environment*.yml         # -> Dependencies
├── conda-lock.yml           # -> Reproducible Environment
├── container                # -> Container Image
└── .github                  # -> Automation and Checks
```

[OB]: https://www.earthdata.nasa.gov/centers/ob-daac
[Help Hub]: https://nasa.github.io/oceandata-notebooks
[GitHub Pages]: https://docs.github.com/en/pages

+++

## GitHub Pages Website

+++

The `docs` folder contains configuration and content for the [Jupyter Book] we host on GitHub Pages.
The tutorials are written in executable MyST Markdown, and publishing the website requires pulling execution results from a cache.
We use [DVC] to share that cache among maintainers as well as to the deployment workflow on GitHub.

> [!IMPORTANT]
>
> Only notebooks listed in `docs/_toc.yml` are built, so adding a new notebook requires updating `docs/_toc.yml`.

[Jupyter Book]: https://jupyterbook.org/
[DVC]: https://dvc.org/

+++

### Execute & Cache Notebooks

+++

The `dvc pull` command retrieves the current notebook cache. Add `--force` to overwrite any conflicting local files.

```{code-cell} ipython3
:scrolled: true

dvc pull
```

The notebooks now available in the cache can be displayed with `jcache`.

```{code-cell} ipython3
jcache notebook --cache-path docs/_cache list --path-length 0
```

We should always keep the tables in release_note_highlights as current as possible, so invalidate the cache for that notebook.

```{code-cell} ipython3
yes | jcache notebook -p docs/_cache invalidate 27
```

If you want to re-execute all notebooks in parallel, for example if you are testing a new container image with updated packages, invalidate the whole notebook cache.

```{raw-cell}
:scrolled: true

# cell type is "Raw" for optional use
yes | jcache notebook -p docs/_cache invalidate --all
```

If you need to add a notebook, modify the next cell to specify its path under "docs/":

```{raw-cell}
# cell type is "Raw" for optional use
jcache notebook -p docs/_cache add --reader myst_nb_md docs/notebooks/oci/oci_data_access.md
sqlite3 docs/_cache/global.db "update nbproject set uri = replace(uri, \"$PWD/\", \"\")"
```

Update the notebook cache as needed by executing notebooks.
We use the isolated virtual environment to make sure the environment configuration is correct.
We use `jcache` directly to achieve parallel execution.

```{code-cell} ipython3
:scrolled: true

jcache project -p docs/_cache execute --executor temp-parallel --timeout -1
```

If notebooks have been successfully executed, the updated notebook cache needs to be made available to the GitHub Action that deploys the website.
Follow the next steps to share any cache updates using DVC and a git commit with changes to `docs/_cache.dvc`.

First "reset" the database to erase spurious changes that would appear to DVC as updates.

```{code-cell} ipython3
sqlite3 docs/_cache/global.db "update nbcache set accessed = created"
sqlite3 docs/_cache/global.db .dump | sqlite3 /tmp/global.db
mv /tmp/global.db docs/_cache/global.db
```

Now check whether the cache has actually changed.

```{code-cell} ipython3
dvc status
```

If the status is *not* "Data and pipelines are up to date." then commit the updated cache with `dvc commit`.

```{code-cell} ipython3
yes | dvc commit
```

Now use `dvc` to push your cache to the remote location accessible to the website build.

```{code-cell} ipython3
:scrolled: true

dvc push
```

Finally, if changes are committed by DVC, then there will be changes you also need to commit with Git.
Use your preferred method of working with Git to stage the `docs/_cache.dvc` changes, commit, and push them.

+++

### Jupyter Book Preview

+++

The next cell builds a static website in `docs/_build/html` using `jupyter-book`.

```{code-cell} ipython3
:scrolled: true

jupyter-book build docs
```

Fix faulty links in the HTML (see [jupyter-book#2271](https://github.com/jupyter-book/jupyter-book/issues/2271#issuecomment-2735366715)).

```{code-cell} ipython3
find docs/_build/html -name '*.html' -print0 | xargs -0 sed -i 's/&amp;amp;/\&amp;/g'
```

Run the next cell to preview the website.
Interrupt the kernel (press ◾️ in the toolbar) to stop the server.

```{code-cell} ipython3
:scrolled: true

python -m http.server -d docs/_build/html
```

> [!NOTE]
>
> On a JupyterHub? Try viewing at [/user-redirect/proxy/8000/](/user-redirect/proxy/8000/).

+++

### DVC Remote Credentials (temporary)

+++

This won't be necessary if we set up AWS CodeBuilder to build the website.

The temporary credentials shown after running the next block in a Python console must be recorded at [GitHub Secrets](https://github.com/nasa/oceandata-notebooks/settings/secrets/actions) before pushing commits that include an update to `docs/_cache.yml`.

```{code-cell} ipython3
python -c '
import os
import boto3

client = boto3.client("sts")

with open(os.environ["AWS_WEB_IDENTITY_TOKEN_FILE"]) as f:
    TOKEN = f.read()

response = client.assume_role_with_web_identity(
    RoleArn=os.environ["AWS_ROLE_ARN"],
    RoleSessionName=os.environ["JUPYTERHUB_CLIENT_ID"],
    WebIdentityToken=TOKEN,
    DurationSeconds=3600
)
secrets = response["Credentials"]
print("AWS_ACCESS_KEY_ID:", secrets["AccessKeyId"], sep="\n", end="\n\n")
print("AWS_SECRET_ACCESS_KEY:", secrets["SecretAccessKey"], sep="\n", end="\n\n")
print("AWS_SESSION_TOKEN:", secrets["SessionToken"], sep="\n", end="\n\n")
'
```

## Dependencies

+++

For every `import` statement, or if a notebook otherwise needs a package installed (e.g. `h5netcdf` as a reader for `xarray`),
make sure the requested package is listed in `environment.yml` with a minimum version.
This environment file, along with several others, lists the packages we use in different scenarios:

1. `environment.yml`: everything the tutorials need to run, and nothing else
1. `environment-lab.yml`: adds a working JupyterLab (see `environment-lab.yml`) and extensions
1. `environment-hub.yml`: adds additional utility to the image built for use as a JupyterHub server
1. `environment-ci.yml`: a minimal tool suite for the workflows run by GitHub Actions
1. `container/environment.yml`: this has one job, which is to manage the Python version

> [!IMPORTANT]
>
> To update any dependency, increase the minimum version requirement for that package in the appropriate environment file.


The dependencies are searched for in three channels: [conda-forge], [conda-pypi], and a self-hosted [wheel channel]. The conda-pypi channel provides "pure Python" packages, and comes before conda-forge in priority order when the environment is solved. The self-hosted wheel channel is first in priority order, but only provides wheels for pure Python packages that are not on PyPI (e.g. `gpig`). Use of the `<channel>::` specification for a given dependency is discouraged, but may be required until a fix lands somewhere else.

[conda-forge]: https://conda-forge.org/packages/
[conda-pypi]: https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/install-packages-from-pypi.html
[wheel channel]: https://conda.github.io/conda-pypi/features/#wheel-channels

+++

## Reproducible Environment

+++

The `conda-lock.yml` file records all packages, with explicit versions, needed by Help Hub users, contributors, and maintainers.
It includes the packages specified in the `environment*.yml` files, along with all their dependencies.
The [conda-lock] tool generates this file, and it is the source for three additional lockfiles used in the following:

1. `container/conda-lock.yml` defines the "notebook" environment built into the container image
1. `docs/conda-lock.yml` is a multi-platform lockfile to share with users
1. `.github/conda-lock.yml` has only what the workflows run by GitHub Actions require

The `conda` and `mamba` commands can create environments from any of these three lockfiles. The top-level `conda-lock.yml` file, however, includes multiple categories and is not currently useable by `conda create`.

[conda-lock]: https://conda.github.io/conda-lock/

+++

If any dependency list is updated in any environment file,
then new lockfiles should be generated, a new image built, and the new image tested by executing all the notebooks.
Realistically, that's unlikely to be done manually for every change,
but it really must be done before updating the `latest` tag on the GitHub Container Registry.

```{code-cell} ipython3
export DOCKER_HOST="unix://$(podman machine inspect --format '{{json .ConnectionInfo.PodmanSocket.Path}}')"
```

```{code-cell} ipython3
:scrolled: true

repo2docker \
  --Repo2Docker.platform=linux/arm64 \
  --subdir container \
  --no-run \
  $PWD
```

```{code-cell} ipython3
:scrolled: true

repo2docker \
  --Repo2Docker.platform=linux/arm64 \
  --volume "$PWD:/srv/lock" \
  --subdir container \
  $PWD sh -c 'LOCK="$PWD/lock"; cd /srv/lock; echo $LOCK'
```

```{code-cell} ipython3
:scrolled: true

repo2docker \
  --Repo2Docker.platform=linux/arm64 \
  --appendix "$(<container/appendix)" \
  --subdir container \
  --no-run \
  $PWD
```

The `container` folder has additional configuration files that [repo2docker] uses to build the container image.
The following command builds and runs the image locally, while the (.github/container-image.yml) workflow causes GitHub to build the image and deploy it to the GitHub Container Registry.

If you have Docker available, you can build the image and run a container locally.

```shell
repo2docker \
    --Repo2Docker.platform=linux/arm64 \
    --appendix "$(< container/appendix)" \
    --user-name "jovyan" \
    container
```

[repo2docker]: https://repo2docker.readthedocs.io/
[repo2docker-action]: https://github.com/marketplace/actions/repo2docker-action

+++

wheel channel

```{code-cell} ipython3
export DOCKER_HOST="unix://$(podman machine inspect --format '{{json .ConnectionInfo.PodmanSocket.Path}}')"
```

```{code-cell} ipython3
:scrolled: true

repo2docker \
  --Repo2Docker.platform=linux/arm64 \
  --appendix "$(<container/appendix)" \
  --subdir container \
  --no-run \
  $PWD
```

## Automation and Checks (WIP)

```{code-cell} ipython3
build-lockfiles
```

We use several automations to get improve code formatting, and run checks or update.
These are implemented using the [pre-commit] tool from the development environment.
You may create hooks to run these automations, as needed, before making any commits.

[pre-commit]: https://pre-commit.com/

```{raw-cell}
pre-commit install
```

You can also run checks over all files chaged on a feature branch or the currently checked out git ref. For the latter:

```{raw-cell}
pre-commit run --from-ref main --to-ref HEAD
```
