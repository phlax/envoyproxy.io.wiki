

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

- disabled form processing as this is slowing down publishing and its not used afaict



