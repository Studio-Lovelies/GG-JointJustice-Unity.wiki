# Knowledge Requirements
This document is dependent on basic knowledge of
- version-control systems
    - more specifically [Git and branches](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [GitHub Actions](https://docs.github.com/en/actions)
- [GitHub Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [Creating executables for a Unity game](https://docs.unity3d.com/Manual/PublishingBuilds.html)


# General
By design, it is possible to build our game in various ways.  
This document outlines all possible ways to generate an executable for all our currently supported platforms (Windows, macOS, Linux) and explains which and why automated build systems are in place.

# Automatically Using GitHub Actions
[GitHub Actions](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/actions) build the game for various platforms [automatically on certain conditions](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/blob/develop/.github/workflows/build.yml#L2-L18).  

Successful execution of all builds is also **required before a Pull Request can be merged**.

These builds serve as **single source of truth**. This has various implications:
- Bugs that only occur here but not locally, should not be treated as flaky, but rather as reliably broken
- Bugs that don't occur here cannot reliably be fixed (and usually indicate an issue with the failing local setup)
- Features that only work outside of these builds should not be considered "completely implemented"


# By Hand Using GitHub Actions
Any change that is **pushed to a branch** on the `Studio-Lovelies/GG-JointJustice-Unity` repository, **can be built using GitHub Actions**:
1. Navigate to the [`Generate builds`-section of the Actions-tab of the repository](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/actions/workflows/build.yml)
2. Click on the `Run workflow`-dropdown at the top right of the center widget
3. Select your branch and keep `Upload to GitHub Releases and itch.io?` set to `false`
4. Click on the green `Run workflow` button
5. After a bit more than 10 minutes your run should've either succeeded or failed
  6.  
      1. ✅ After successful execution you can select the run and download game builds from the [`Artifact`-section at the bottom of the page](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/actions/runs/1793396231#:~:text=Show%20more-,Artifacts,-Produced%20during%20runtime)
      2. ❌ On failed execution, you can inspect the `Build for [PLATFORM]`-steps to see the full error log

## You can also fork the repository and run builds on your fork.  
**Do note:** Your first build will fail and require you to save the string generated inside `Request activation file 🔑` as a [encrypted GitHub Secret](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository) named `UNITY_LICENSE`.  
After that, re-running the build process should succeed.

# By Hand Locally
[The Unity build settings window](https://docs.unity3d.com/Manual/PublishingBuilds.html) can be used to generate builds for whichever platform you want without any additional setup.