We use Azure Pipelines with [GitVersion](https://gitversion.readthedocs.io/en/latest/) to automatically create NuGet packages on each merge in master branch. The version matches with [SemVer](https://semver.org/).

Version template: `v{major}.{minor}.{patch}`.

By default CICD pipeline increments `{patch}`, pushes package to [NuGet](https://www.nuget.org/packages/Aquality.Selenium/) and creates [GitHub Release](https://github.com/aquality-automation/aquality-selenium-dotnet/releases).

If you need to increment `{minor}` you can simply add `+semver: feature` or `+semver: minor` string to merge commit on GitHub.

If you need to increment `{major}` you can simply add `+semver: breaking` or `+semver: major` string to merge commit on GitHub.
