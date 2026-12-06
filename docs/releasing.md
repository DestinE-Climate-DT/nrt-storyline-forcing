# Releasing

Every change reaches `main` through a pull request that adds its line under `## Unreleased` in
`CHANGELOG.md`. A release is then one more pull request and a tag.

1. **Release pull request**, from `release/vX.Y.Z`: rename `## Unreleased` to
   `## vX.Y.Z - YYYY-MM-DD`, set `version` and `date-released` in `CITATION.cff`, and update the
   README's Status. Merge it once CI passes.
2. **Zenodo, once per repository**: a repository admin signs in to Zenodo with GitHub and switches
   the repository on under Settings, GitHub. If it is not listed, an organization owner has to
   grant the Zenodo application access to the organization. From then on Zenodo archives every
   published GitHub release, with the metadata in `CITATION.cff`.
3. **Tag the merge commit** and push the tag:

   ```bash
   git fetch origin && git tag -a vX.Y.Z -m vX.Y.Z origin/main && git push origin vX.Y.Z
   ```

4. **Publish a GitHub release** from the tag, with the CHANGELOG section as its notes. Check
   that the Zenodo record shows the version, the authors and the licence.
5. **After the first archived release**, add the concept DOI, which resolves to the latest
   version, to `CITATION.cff` (`doi:`) and to the README.

Never move or delete a published tag: Zenodo has already archived it, and the record would no
longer match the code. A mistake is fixed in a new patch release.

The operational clones then move to the tag as [deployment.md](deployment.md) describes.
