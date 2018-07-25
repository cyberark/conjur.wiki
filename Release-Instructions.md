## Release Version and Changelog
**Please use the [release script](https://github.com/cyberark/conjur/blob/master/release) for this step.**

Update the changelog by adding the version to the unreleased changes section, and bump the version file. E.g.: https://github.com/cyberark/conjur/commit/6b618ff2707ba2269676ebe77fbb62e32d872f9b

Commit your changes with `git commit -am "v[version]"`.

Tag the release with `git tag -a v[version] -m "v[version] release"`.

Push with `git push --follow-tags`.

## Github Release

Draft a new release at https://github.com/cyberark/conjur/releases/new. Use the tag you just pushed and fill out the changelog in the body.

## Publishing AMIs

Run the AMI builder at https://jenkins.conjur.net/job/cyberark--conjur-aws/job/master/. Find the artifacts `us-east-1.yml` and `copied-amis.json` to collect the AMI IDs for various regions.

## Announcement

Post an announcement to #conjur-announce in the following format:

````
Version v[version] of Conjur OSS has been released.
Get it with: docker pull cyberark/conjur:[version]
AMI IDs:
* ...
Changes:
* ...
````

## Locations
The image can be found at:
* Quay: https://quay.io/repository/cyberark/conjur
* Docker Hub: https://hub.docker.com/r/cyberark/conjur/
* Internal registry: http://registry2.itci.conjur.net:8080/repository/conjur?tagsPerPage=all
* Artifactory: debian-private/conjur-possum

## TODO

* Sharing with Tackle
* AWS Marketplace updates