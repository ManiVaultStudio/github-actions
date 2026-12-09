# Migrating the ManiVault Studio build system from conan (v1) to vcpkg

## Conventions

`conan system`: indicates the old conan v1 + artifactory based system
`vcpkg system`: indicates a system based entirely on vcpkg dependencies


## Introduction

Sections will be added as needed.

## Plugin building: CI and development

### Plugin and core goals: enable the Plugins and core to be built in several environments. 

1. Fully automated in the CI to check validity in a curated environment
2. On the desktop using DevBundle for development and debug
3. Local build in a manually created development environment (however 2. is preferred)

### Dependency management

Purpose: dependency management refers to binary and source compile time dependencies neede to build core or a plugin.

#### In the `conan system`

Dependencies were added using two techniques - conan or FetchContent. Previous use of submodules was deprecated in favour of one of these.

1. For CI and desktop: A 3rd-party package built by conan and placed in the artifactory, binary retrieved using cmake script.
2. For CI only: ManiVault core built on the CI and placed in artifactory - retrieved by conan extension.
3. For CI and desktop: A CMake FetchContent or CPM package inclusion
4. For CI and desktop: vcpkg sourced 3rd-party package

#### In the `vcpkg system`

With vcpkg the options are simpler. The goal is to handle everythin via vcp as this ensures dependency 
consitency but FetchContent/CPM CMake techniques are still supported for flexibility (requires a special vcpkg setting)

1.
    a. For CI and desktop: 3rd-party packages from the microsoft vcpkg registry
    b. For CI and desktop: 3rd-party packages (not supplied by microsoft) from the ManiVault own registry
2. For CI and desktop: ManiVault core and core-extensions (i.e. data plugins) supplied using vcpkg overlays
3. For CI and Desktop: Using FetchContent of CPM in CMake. *Prefer* to add these to the ManiVault registry in 1.b.

#### Internal ManiVault build dependency information

On the desktop (i.e. DevBundle system) all ManiVault internal dependencies for a configuration are handled by the contents of the bundle. However 3-party dependencies still rely on one of the following;

##### In the `conan system`

Dependency versions either 
1. CI only: ManiVault dependencies in the conanfile (in the case of data plugins) or derived from the branch name using rules-support

##### In the `vcpkg system`

1. CI and desktop: dependencies in a .toml (name t.b.d.)


### Plugin runtime information

Purpose: information needed for the runtime identification and safe loading of a plugin. Information specfies

##### In the `conan system`

1. Where in the menu system the plugin should be added
2. Runtime dependencies - other plugins
3. Compatible core versions- one of

##### In the `vcpkg system`

1. Where in the menu system the plugin should be added
2. Runtime dependencies - other plugins
3. Compatible core versions - one or more

Note. the build version of core is not necessarily the same as supported versions of the core (? correct ?) so these should be maintained separately.




