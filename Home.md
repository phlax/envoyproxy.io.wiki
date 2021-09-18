### envoyproxy.io temporary build repo

This is a hard fork of the https://github.com/envoyproxy/envoyproxy.github.io/ repo

It has had ~the following commands applied in order to fix the size/diff issues in the original:

```console

$ git clone https://github.com/envoyproxy/envoyproxy.github.io/
$ cd envoyproxy.github.io
$ git filter-branch -f --tree-filter "git rm -rf --cached --ignore-unmatch docs/envoy/latest" HEAD
$ git filter-branch -f --prune-empty --tag-name-filter cat -- --all
$ git clone file://$(pwd) newcopy
$ cd newcopy
$ git for-each-ref --format="delete %(refname)" refs/tags/ | git update-ref --stdin
$ git gc --prune=now

```

which basically removes `docs/envoy/latest` from the commit tree, removes empty commits, and then clones and prunes the repo to get rid of any reflog garbage