## Release Version and Changelog
Perform the following steps WITHOUT committing changes. Changes will be committed when the `release` script is run.

1. Update `CHANGELOG.md`, moving all unreleased changes under an appropriate version heading. Make sure to update the diffs at the bottom of the file as well.
2. Update `VERSION` with the new version.
3. Run `./release` - Creates and pushes a version tag based on the `VERSION` file contents.

## Github Release

Draft a new release at https://github.com/cyberark/conjur/releases/new. Use the tag you just pushed and fill out the changelog in the body.

## Publishing AMIs

Run the [AMI builder](https://jenkins.conjur.net/job/cyberark--conjur-aws/job/master/build) Jenkins job with `v#.#.#` as the `CONJUR_VERSION` parameter. Find the artifacts `us-east-1.yml` and `copied-amis.json` to collect the AMI IDs for various regions.

## Announcement

Post an announcement to #conjur-announce in the following format:

````
Version v[version] of Conjur OSS has been released.
Get it with: docker pull cyberark/conjur:[version]
AMI IDs:
```
* ...
```
Changes:
```
* ...
```
````

## Update the Marketplace
TBA: See Gary or Matt

## Locations
The image can be found at:
* Quay: https://quay.io/repository/cyberark/conjur
* Docker Hub: https://hub.docker.com/r/cyberark/conjur/
* Internal registry: http://registry2.itci.conjur.net:8080/repository/conjur?tagsPerPage=all
* Artifactory: debian-private/conjur-possum

## TODO

* Sharing with Tackle
* AWS Marketplace updates