### Branch use policy

Used branches:
* unstable
* stable
* release

Controversial changes, untested fixes and new features go to feature-branches, which are merged into **unstable**. Additional per-feature fixes go to these feature-branches and are re-merged into **unstable** again. Once stabilization happens, feature-branch is merged into **stable** and has to be closed.

Unstable is never directly merged into **stable**.

Trivial fixes and tested changes are merged directly into **stable**. This branch is a candidate for the next release.

Releases are branched from **stable** branch and are merged into **release** branch.

Branch mapping for freefeed-react-client:
* unstable - unstable.freefeed.net
* stable - stable.freefeed.net
* release - beta.freefeed.net

### Use of PR labels

* `unstable` label means "merge PR into feature branch and then merge that feature branch into unstable"
* `stable` means "merge PR into stable branch and then merge stable branch into unstable"

