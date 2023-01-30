# Knowledge requirements
This document depends on basic knowledge of
- version-control systems
    - more specifically [Git and branches](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [GitHub Actions](https://docs.github.com/en/actions)
- [GitHub Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [Creating executables for a Unity game](https://docs.unity3d.com/Manual/PublishingBuilds.html)

# General
By design, you can build the game in various ways.  
This document outlines all possible ways to generate an executable for Windows, macOS, Linux, and supported automated build systems.

# Automatically using GitHub Actions
[GitHub Actions](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/actions) build the game for various platforms [automatically on certain conditions](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/blob/develop/.github/workflows/build.yml#L2-L18).  

All automated builds need to complete without issues **before maintainers can integrate Pull Requests**.

These builds serve as **single source of truth**. Meaning you need to treat:
- bugs that **occur inside automated builds** but **not locally**, as **reliably broken** rather than flakey
- bugs that **don't occur inside automated builds** as **unreproducible** - this typically indicates an issue with the local setup they occur in
- features that **break inside automated builds** as **incomplete**

# By hand, using GitHub Actions
Using GitHub Actions you may build any change you **push to a branch** on the `Studio-Lovelies/GG-JointJustice-Unity` repository:
1. Navigate to the [`Generate builds`-section of the Actions-tab of the repository](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/actions/workflows/build.yml)
2. Click on the `Run workflow`-dropdown at the top right of the center widget
3. Select your branch and keep `Upload to GitHub Releases and itch.io?` set to `false`
4. Click on the green `Run workflow` button
5. After around 15 minutes, inspect the result of your build:
  1.  
      1. ✅ After a successful build, you can select the run and download game builds from the [`Artifact`-section at the bottom of the page](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/actions/runs/1793396231#:~:text=Show%20more-,Artifacts,-Produced%20during%20runtime)
      2. ❌ After a broken build, you can inspect the `Build for [PLATFORM]`-steps to see the full error log

## You can also fork the repository and run builds on your fork
**Important:** your first build fails and requires you to save the string generated inside `Request activation file 🔑` as an [encrypted GitHub Secret](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository) named `UNITY_LICENSE`.  
After that, re-running the build process should succeed.

# By hand, locally
Use [the Unity build settings window](https://docs.unity3d.com/Manual/PublishingBuilds.html) to generate builds for whichever platform you want.