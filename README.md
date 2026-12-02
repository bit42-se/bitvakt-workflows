bitVakt workflows
=================

[![bitVakt: CVEs tracked](badge.svg)](https://bitvakt.com)

GitHub Actions for [bitVakt](https://bitvakt.com), which tells you which CVEs
can reach the product you build.


The nightly build
-----------------

One step in the workflow that builds your image sends that build's SBOM to
bitVakt as the project's **nightly build**: your development branch as of
today.  bitVakt then says, for every CVE that is exposed in a release you
have shipped, whether the nightly build still has it: "fixed in the nightly
build of 2 December", or still open.

```yaml
- uses: bit42-se/bitvakt-workflows/nightly@v1
  if: github.ref == 'refs/heads/main'
  with:
    project: acme/router                    # <organization>/<project> in bitVakt
    flavor: x86_64                          # as your releases are registered
    sbom: output/cyclonedx-sbom.json
    objects: output/build                   # optional: the build's object list
    exclude: |                              # optional: paths the list leaves out
      build/acme-secret
      build/vendor-blob
    key: ${{ secrets.BITVAKT_KEY }}
```

What it sends is the SBOM, and with `objects` the build's object list: the
paths of the object files the build produced.  bitVakt keeps the
paths its checks read and drops the rest.  No source, no image, no artifact,
and never a file's contents.  The step is two requests made with `curl`,
written out in [`nightly/action.yml`](nightly/action.yml): there is nothing
else to read.

### Leaving paths out

The object list holds paths only, but a path can say something: the names of
the files in your own code.  Give `exclude` the paths that are not to leave
the build, one per line, and an object file whose path contains one of them is
not sent:

```yaml
    exclude: |
      build/acme-secret
      /drivers/acme/
```

With the lines above, `output/build/acme-secret-1.2/src/key.o` and
`output/build/linux-6.12/drivers/acme/phy.o` stay where they are.  A line is
matched as it is written, anywhere in the path: no patterns.  bitVakt works
with what it is given, so what is left out is only not checked.

| Input | | |
|---|---|---|
| `project` | required | The project in bitVakt, as in its address: `<organization>/<project>`. |
| `flavor` | | The flavor this build is: a Buildroot defconfig without `_defconfig`, a Yocto image. A nightly build answers for the releases of its own flavor, so use the names your releases are registered under. |
| `sbom` | required | The SBOM the build wrote. Buildroot's CycloneDX, or Yocto's SPDX: a `.spdx.json`, or the image's `.spdx.tar.zst` as it is. |
| `objects` | | The build's output directory: `output/build` in Buildroot, the build directory in Yocto. The paths of the object files under it are sent as the build's object list, which tells bitVakt what the build compiled, and so which CVEs are in code it never built. A file with one path per line works too. |
| `exclude` | | Paths to leave out of the object list, one per line: an object file whose path contains one of them is not sent. For the directories of your own code, when their file names are not to leave the build. |
| `key` | required | The project's pipeline key, from a secret. |
| `server` | | The bitVakt server. Default `https://bitvakt.com`. |
| `fail-on-error` | | `true` to fail the step when the nightly build could not be sent. Default `false`. |

Output: `kept`, `"true"` when today's was already in.


### How it behaves

- **Once a day.** bitVakt keeps a flavor's first nightly build of a day (UTC)
  and answers the rest of that day with it.  Run the step on every build of
  your main branch; nobody has to count.
- **It never fails your build**, unless you ask it to.  A server that cannot
  be reached, a wrong key, a full project: each is a warning on the run, and
  the step passes.
- **Ephemeral.**  A nightly build replaces the one before it, with everything
  bitVakt found in it.  One that is not replaced for thirty days is removed.
  A project can have a nightly build in ten flavors.
- **Members only.**  A nightly build is never public, takes no artifact, and
  uses nothing of your plan.  Nothing is reviewed or decided in it.


### The SBOM

**Buildroot** writes it from a configured tree:

```sh
make show-info | utils/generate-cyclonedx > output/cyclonedx-sbom.json
```

**Yocto** writes it with the image when `create-spdx` is inherited: the
image's `.spdx.json` (SPDX 3.0) or `.spdx.tar.zst` (SPDX 2.2) under
`tmp/deploy/images/<machine>/`.


### The key

An owner creates a **pipeline key** on the project's settings page in
bitVakt; store it as the secret `BITVAKT_KEY`.  The key is the project's, not
a member's: it registers that project's builds and reaches nothing else, and
it keeps working whoever leaves.

Run the step on your main branch only.  A pull request is not your
development branch, and a pull request from a fork has no secrets: the step
then warns that the key is missing and passes.


### As a job of its own

`.github/workflows/nightly.yml` is the same as a workflow to call, for a
pipeline that would rather add a job than a step.  It runs on a runner of its
own, so the build hands it the SBOM as an artifact; it cannot send the
object list.  The file's head has an example.


### Without GitHub

The step is one request, and a second for the object list, which any
pipeline can make:

```sh
curl -T output/cyclonedx-sbom.json -H "Authorization: Bearer $BITVAKT_KEY" \
  https://bitvakt.com/api/v1/projects/acme/router/builds/nightly/x86_64

find output/build -name '*.o' | curl -T - -H "Authorization: Bearer $BITVAKT_KEY" \
  https://bitvakt.com/api/v1/projects/acme/router/builds/nightly/x86_64/objects
```


The badge
---------

A project whose CVEs are tracked in bitVakt can say so in its README.  The
image is served from this repository, and the link goes to the project's own
page in bitVakt:

```markdown
[![bitVakt: CVEs tracked](https://raw.githubusercontent.com/bit42-se/bitvakt-workflows/main/badge.svg)](https://bitvakt.com/acme/router)
```

For a project that is not public, link to <https://bitvakt.com> instead.
