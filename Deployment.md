# Deployment
Steps:
1. Go to website: do-ci.dsi.ic.ac.uk
2. `Build core` / `build bridge` / `build client`
3. This will also deploy automatically (ie running deploy core too)
4. This is deploying from dev branch => merge from v0.3.0 to dev
5. Should see green success
6. If failed, click `settings` -> `build steps`, and one of the build steps has a problem 

## Deployment of client Electron app
There is a deployment script that deploys and installs the Electron app into every nodes.

- **Windows app** is an application provided by microsoft for Mac users to control windows machines remotely.
- **Gateway machine** is the physical machine in the cupboard outside of meeting room, that allows access to the nodes.

Steps:
1. After making changes, build on ci pipeline
2. Download the .exe file
3. Copy the exe file into the gateway machine where the script is 
4. Run the deployment script: `1..32 | %{ & .\deploy.ps1 ("gdo-{0:D2}" -f $_) }` (means: in for loop indexed 1-32 run deploy.ps1 script into gdo 01, 02...32 => all 32 nodes have the same update)
5. Or can just run the script on a specific node without for loop

Notes:
- Each node has a config files because there is a different url for them to load.
- There might be a better way to integrate this deployment into ci pipeline or not

## Take demos to production
Steps:
1. Build from create-ove-demo repo
2. Build a ci pipeline for this demo like for the other demos
3. Which then build the docker images (hosted internally) store in do-registry

**Private NPM package registry**
- As part of this, a private NPM package registry is introduced.

- A private NPM registry is an internal package server that stores versioned JavaScript/TypeScript packages, similar to the public npm registry, but restricted to our organization.

- The CI pipeline builds the package and publishes a version to this private registry automatically.

- Once published, any project with the correct `.npmrc` configuration (registry URL + authentication token) can install the package using:
  - `npm install @our-org/package-name`
  - No cloning, building, or manual linking required (which is the old way)

- This makes internal packages behave like normal third-party dependencies:
  - Versioned
  - Reproducible
  - Easy to upgrade
  - Clean dependency management

- Previously, the old renderer relied on packages published to the public npm registry.
  - It is unclear whether we still have authenticated access to publish or manage those packages.
  - Relying on public npm introduces ownership and access risks.
