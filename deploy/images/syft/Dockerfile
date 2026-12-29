# Syft's one pin: build.yml's sbom job runs this image by version and digest to make the SBOMs its signing job attests,
# read from here, from the workflow's own commit. No workflow writes the version again (test/syft-pin.test.ts). Nothing builds
# this file. Software Factory's daily scan lists its pin and the factory moves it, here rather than under .github/,
# where no pull request of the factory's writes, so the move of this file is the whole change, and its merge builds and
# signs with the new Syft (build.yml's paths).
FROM ghcr.io/anchore/syft:v1.54.0@sha256:0356562f495d432056237fbea5cbc2d4839c9c75cd500784a66de2e7cc95ca7c
