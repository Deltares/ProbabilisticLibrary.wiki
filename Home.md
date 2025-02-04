To create a release, the steps below need to be executed.

1. Increase the version in the .csproj file.
This is done in a branch, which is merged with a squash commit.
2. Tag the version in GitHub.
   ```bash
   git tag -a v<major>.<minor>.<patch> -m "<Description>"
   git push origin v<major>.<minor>.<patch>
   ```
3. Create release notes.
These can be generated [here](https://github.com/Deltares-research/GeoLab-Suite/releases).
4. Pin the latest version in TeamCity.
Add a pin with tag `v<major>.<minor>.<patch>` on the build on main of all build configurations in [Continuous Delivery](https://dpcbuild.deltares.nl/project/GeoLabSuite_2_ContinuousDelivery?projectTab=overview&mode=builds).

The deployment to the server can be done manually as described [here](https://github.com/Deltares-research/GeoLab-Suite/wiki/Deployment#server-deployment).
