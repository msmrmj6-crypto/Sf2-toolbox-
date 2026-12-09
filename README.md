# SF2 Toolbox

An independent Android companion toolbox for Steel and Flesh 2. The game APK is not included.

## First milestone

This repository contains a minimal Android app shell and a GitHub Actions workflow that builds a debug APK. When repository signing secrets are configured, the workflow also creates a signed release APK.

## Build

GitHub Actions runs on pushes to `main` and can also be started manually from the Actions tab. After a successful run, download the `SF2-Toolbox-debug` artifact. If signing secrets are configured, download `SF2-Toolbox-release-signed` for the signed release build.

## Important

The initial APK only verifies the Android project and build pipeline. It does not modify the game or include gameplay features yet. Any future feature must be checked for technical feasibility and Android permissions first.
