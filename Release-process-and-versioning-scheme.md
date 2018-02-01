## Versioning

Zircon follows a versioning scheme which is reminiscent to JetBrains' versioning strategy but with a twist:

`YYYY.r.p` (year, release, patch)

Every release is prefixed with a *year*. After the *year* there is a release number which is monotonous increasing number (e.g. `1, 2, 3, n`). With every *year* this number resets and starts over from `1`.

`p` is a patch release which is either a **bugfix** or a new feature. The same rules apply to `p` which apply to `r` (see above).

## Bugfix releases

A bugfix release goes to Maven (like [this](https://mvnrepository.com/artifact/org.codetome.zircon/zircon/2017.3.1) one), while a feature release is just a *tag* on github and it is postfixed with `-SNAPSHOT` (like [this](https://github.com/Hexworks/zircon/releases/tag/2017.3.2-SNAPSHOT) one).

If you want to use a `SNAPSHOT` release you can use [Jitpack](https://jitpack.io/) to fetch it from GitHub.

**Note that `SNAPSHOT` releases may contain previews of features which are not complete and/or APIs which might change in a "real" release so bear this in mind.** I suggest that you should only use `SNAPSHOT` releases if you want to try out a feature.

## `SNAPSHOT` releases

`SNAPSHOT`s are closely associated with our [project Board](https://github.com/Hexworks/zircon/projects/2): from every completed task which is either an *enhancement* or a *feature* you can expect a `SNAPSHOT` to be created.

Check the [GitHub releases](https://github.com/Hexworks/zircon/releases) page to see which `SNAPSHOT`s are available.

An example Jitpack dependency:

```groovy
    dependencies {
        compile 'com.github.Hexworks:zircon:2018.1.0-SNAPSHOT'
    }
```

