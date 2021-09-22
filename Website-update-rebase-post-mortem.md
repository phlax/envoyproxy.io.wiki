

### challenges

- size of existing repo made cost (time/resources) of doing anything prohibitive
- difficulty of testing Envoy postsubmit scripts ahead of time
- slow publishing time on netlify (not sure if this is due to large number of docs or some other post-processing issue. Either way, im thinking we can figure out how to speed this up a bit)

### issues on the day

- script to get last commit in Envoy was incorrect (`git log --pretty` doesnt seem to include first commit)
- script in website to copy out docs was wrong (i was vaguely aware this might be so, but thought it would be an easyfix, it turns out it broke envoy CI temporarily)
- there was no implementation of last published docs discovery, which required a temporary hack to workaround

### resolutions

- PR to fix issues on Envoy side raised
- last published docs discovery added to website builder script

### further actions

- updated build image and python versions
- disabled form processing as this is slowing down publishing and its not used afaict
- the v slow publishing is mostly due to minimizing the assets for all of the published docs versions, this could probs be resolved:
  - manually minimize all of the assets for historical versions
  - add a minimizer in the sphinx build so new release versions are pre minimized
  - add a minimizer in netlify so that the latest docs builds are minimized
  - disable netlify minimizer
  - (add py lib to wrap minimizer tools in envoy/website ci)
- reduce size of assets, eg logo which is copied many times is quite large - possibly replace with svgs in some cases
- updated ruby version and gems, resolved dependabot critical/high sev vulns
- add some better testing to prevent broken builds, and alert when they happen
- site broke again, not exactly clear why... (afaict there is a problem with netlify cache, builds fail/hang if you dont clear it, investigating further)

### other comments

- netlify has some issues of its own:
  - on one of my PRs it showed a link to a ~random other netlify account (team memebers personal site afaict)
  - builds can just hang - ive seen this quite a few times now, and end up cancelling and rebooting the build
  - log handling is foo and can crash the browser/page 8(
- im not sure if the problem we had last week with netlify was actually caused by download size from repo, it may have been caused by size/timeout uploading the site once processed. I think this partly because when i tried to build the cloned site it failed similarly - the only thing i could do to make it work was prevent it copying out the historical versions.






