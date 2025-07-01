Welcome to the Ubiquity.NET.Versioning repository maintenance wiki!

>[!IMPORTANT]
This wiki is intended to provide details on the current state of _**building**_ and maintaining the active branch of this
 repository. It is __****NOT****__ a source of documentation for how to _**USE**_ the library. For that see the formal
  [documentation](https://ubiquitydotnet.github.io/Ubiquity.NET.Versioning/)

Concepts of relevance
* [[OneFlow]]
    - This repository follows the one flow model maintaining only a common active branch.
        - The `main` branch is setup to track the latest release so it is easy to get to the source for the most recent
          release build vs active development which is not yet released.
* [[GitHub Actions]]
    - PR and CI builds
        - Test file processing
    - Release builds
* [[Build scripts]] for building (and local testing of a build)
    - PowerShell drives most of the build infrastructure
        - makes reproducing issues locally much easier
* [[Known issues and Workarounds]]
    - There are some restrictions/limitations in the language, runtime or dependencies used in this repo and this describes
      how they are dealt with.
* [[Release Management]]
    - Describes the process of release management for this repository