About filament-feedstock
========================

Feedstock license: [BSD-3-Clause](https://github.com/conda-forge/filament-feedstock/blob/main/LICENSE.txt)

Home: https://github.com/google/filament

Package license: Apache-2.0 AND BSD-2-Clause AND BSD-3-Clause AND MIT AND Zlib

Summary: Real-time physically based rendering engine

Development: https://github.com/google/filament

Filament is a real-time physically based rendering engine for Android,
iOS, Windows, Linux, macOS, and WebGL2. This package provides host-side
command line tools and a constrained shared C++ development surface for
downstream consumers.
The image and ktxreader libraries are built shared, so Filament's vendored
Basis Universal transcoder is linked into libktxreader rather than shipped
as a static archive.
The optional filament-bluegl-static output carries the static BlueGL
loader on Windows, where it is not part of the shared library surface.
It ships no headers: BlueGL's own headers bundle GL/glcorearb.h, which
would collide with other OpenGL header packages.
The optional filament-filagui-static output is built against Dear ImGui
1.92.9 docking headers but does not package or link an ImGui
implementation. Consumers must link exactly one matching implementation:
conda-forge's mainline imgui package or their own docking build.
The optional filament-gltfio output adds the shared glTF loader
(libgltfio_core, ubershader materials only) and the default ubershader
archive as a data-only static library. It is not built for Windows yet.
Linux x86-64 packages provide mutually exclusive x11 and wayland build
variants. X11 remains the default; request filament=*=wayland_* for native
Wayland support, which uses Filament's Vulkan backend.

Current build status
====================


<table><tr>
    <td>GitHub Actions</td>
    <td>
      <a href="https://github.com/conda-forge/filament-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/conda-forge/filament-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
    
  <tr>
    <td>Azure</td>
    <td>
      <details>
        <summary>
          <a href="https://dev.azure.com/conda-forge/feedstock-builds/_build/latest?definitionId=29261&branchName=main">
            <img src="https://dev.azure.com/conda-forge/feedstock-builds/_apis/build/status/filament-feedstock?branchName=main">
          </a>
        </summary>
        <table>
          <thead><tr><th>Variant</th><th>Status</th></tr></thead>
          <tbody><tr>
              <td>osx_64</td>
              <td>
                <a href="https://dev.azure.com/conda-forge/feedstock-builds/_build/latest?definitionId=29261&branchName=main">
                  <img src="https://dev.azure.com/conda-forge/feedstock-builds/_apis/build/status/filament-feedstock?branchName=main&jobName=osx&configuration=osx%20osx_64_" alt="variant">
                </a>
              </td>
            </tr>
          </tbody>
        </table>
      </details>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-filament-green.svg)](https://anaconda.org/conda-forge/filament) | [![Conda Downloads](https://img.shields.io/conda/dn/conda-forge/filament.svg)](https://anaconda.org/conda-forge/filament) | [![Conda Version](https://img.shields.io/conda/vn/conda-forge/filament.svg)](https://anaconda.org/conda-forge/filament) | [![Conda Platforms](https://img.shields.io/conda/pn/conda-forge/filament.svg)](https://anaconda.org/conda-forge/filament) |
| [![Conda Recipe](https://img.shields.io/badge/recipe-filament--bluegl--static-green.svg)](https://anaconda.org/conda-forge/filament-bluegl-static) | [![Conda Downloads](https://img.shields.io/conda/dn/conda-forge/filament-bluegl-static.svg)](https://anaconda.org/conda-forge/filament-bluegl-static) | [![Conda Version](https://img.shields.io/conda/vn/conda-forge/filament-bluegl-static.svg)](https://anaconda.org/conda-forge/filament-bluegl-static) | [![Conda Platforms](https://img.shields.io/conda/pn/conda-forge/filament-bluegl-static.svg)](https://anaconda.org/conda-forge/filament-bluegl-static) |
| [![Conda Recipe](https://img.shields.io/badge/recipe-filament--filagui--static-green.svg)](https://anaconda.org/conda-forge/filament-filagui-static) | [![Conda Downloads](https://img.shields.io/conda/dn/conda-forge/filament-filagui-static.svg)](https://anaconda.org/conda-forge/filament-filagui-static) | [![Conda Version](https://img.shields.io/conda/vn/conda-forge/filament-filagui-static.svg)](https://anaconda.org/conda-forge/filament-filagui-static) | [![Conda Platforms](https://img.shields.io/conda/pn/conda-forge/filament-filagui-static.svg)](https://anaconda.org/conda-forge/filament-filagui-static) |
| [![Conda Recipe](https://img.shields.io/badge/recipe-filament--gltfio-green.svg)](https://anaconda.org/conda-forge/filament-gltfio) | [![Conda Downloads](https://img.shields.io/conda/dn/conda-forge/filament-gltfio.svg)](https://anaconda.org/conda-forge/filament-gltfio) | [![Conda Version](https://img.shields.io/conda/vn/conda-forge/filament-gltfio.svg)](https://anaconda.org/conda-forge/filament-gltfio) | [![Conda Platforms](https://img.shields.io/conda/pn/conda-forge/filament-gltfio.svg)](https://anaconda.org/conda-forge/filament-gltfio) |

Installing filament
===================

Installing `filament` from the `conda-forge` channel can be achieved by adding `conda-forge` to your channels with:

```
conda config --add channels conda-forge
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install filament filament-bluegl-static filament-filagui-static filament-gltfio
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install filament filament-bluegl-static filament-filagui-static filament-gltfio
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add filament filament-bluegl-static filament-filagui-static filament-gltfio
# for installing globally
pixi global install filament filament-bluegl-static filament-filagui-static filament-gltfio
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `filament` available on your platform:

<details>
<summary>With conda</summary>

```
conda search filament --channel conda-forge
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search filament --channel conda-forge
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search filament --channel conda-forge
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search filament --channel conda-forge

# List packages depending on `filament`:
mamba repoquery whoneeds filament --channel conda-forge

# List dependencies of `filament`:
mamba repoquery depends filament --channel conda-forge
```

</details>



About conda-forge
=================

[![Powered by
NumFOCUS](https://img.shields.io/badge/powered%20by-NumFOCUS-orange.svg?style=flat&colorA=E1523D&colorB=007D8A)](https://numfocus.org)

conda-forge is a community-led conda channel of installable packages.
In order to provide high-quality builds, the process has been automated into the
conda-forge GitHub organization. The conda-forge organization contains one repository
for each of the installable packages. Such a repository is known as a *feedstock*.

A feedstock is made up of a conda recipe (the instructions on what and how to build
the package) and the necessary configurations for automatic building using freely
available continuous integration services. Thanks to the awesome service provided by
[Azure](https://azure.microsoft.com/en-us/services/devops/) and [GitHub](https://github.com/)
it is possible to build and upload installable packages to the
[conda-forge](https://anaconda.org/conda-forge) [anaconda.org](https://anaconda.org/)
channel for Linux, Windows and OSX respectively.

To manage the continuous integration and simplify feedstock maintenance,
[conda-smithy](https://github.com/conda-forge/conda-smithy) has been developed.
Using the ``conda-forge.yml`` within this repository, it is possible to re-render all of
this feedstock's supporting files (e.g. the CI configuration files) with ``conda smithy rerender``.

For more information, please check the [conda-forge documentation](https://conda-forge.org/docs/).

Terminology
===========

**feedstock** - the conda recipe (raw material), supporting scripts and CI configuration.

**conda-smithy** - the tool which helps orchestrate the feedstock.
                   Its primary use is in the construction of the CI ``.yml`` files
                   and simplify the management of *many* feedstocks.

**conda-forge** - the place where the feedstock and smithy live and work to
                  produce the finished article (built conda distributions)


Updating filament-feedstock
===========================

If you would like to improve the filament recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`conda-forge` channel, whereupon the built conda packages will be available for
everybody to install and use from the `conda-forge` channel.
Note that all branches in the conda-forge/filament-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@jeongseok-meta](https://github.com/jeongseok-meta/)

