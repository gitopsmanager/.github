# Contributing to GitOps Manager's open-source repositories

Fixes and improvements are welcome. This page applies to every public
repository in this organisation that doesn't have a contributing guide of its
own.

## How to contribute

1. **Fork** the repository and make a branch for your change.
2. **Test it** yourself, from your fork, with your own cloud accounts and
   credentials. Nothing in these repositories deploys anywhere by itself, and
   you never need access to anything of ours.
3. **Open a pull request** to `main`. Say what the change does and what you
   tested it on: the cloud, the versions and the date.
4. **Sign the Contributor License Agreement**, once for each repository you
   contribute to. Read the
   [agreement](https://github.com/gitopsmanager/cla/blob/main/CLA.md), then
   post this sentence as a comment on your pull request, exactly as written:

   > I have read the GitOps Manager Contributor License Agreement at https://github.com/gitopsmanager/cla/blob/main/CLA.md and I hereby sign it.

   You keep ownership of your work. If you don't, a bot asks within the hour.
   Once you have signed, the `cla` check on a later pull request or on new
   commits turns green within the hour: comment `recheck` to have it look at
   once. How it works is in the
   [cla repository](https://github.com/gitopsmanager/cla).
5. **Review.** A maintainer reads every change before it is merged. Pushing
   new commits after an approval asks for the review again.

For anything larger than a fix, open an issue first, so nobody builds
something that can't be merged.

## What a maintainer checks

That the change does what it says and nothing else: no image from a registry
that isn't the component's own, no permissions wider than it needs, no script
that downloads and runs something, nothing that reads secrets or sends data
out. Changes that are hard to read take longer.

## Found a problem but not fixing it?

Open an issue in the repository, with what you ran, what you expected and
what happened. That is a contribution too.

## Security

Please don't report a vulnerability in a public issue. Use the repository's
**Security** tab, **Report a vulnerability**: the report reaches only the
maintainers.

## Licences

Each repository's `LICENSE` file says which licence it is under: Apache 2.0
for the stack and the bootstrap repositories, MIT for the GitHub actions.
Your contribution goes in under that licence, and the agreement you sign
covers how GitOps Manager, S.L. may use it.
