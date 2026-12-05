# Git Town GitHub Action Release Instructions

To release a new version of this action:

- in a branch:
  - update `1.3.4` everywhere
  - run `npm run pitstop` to fix, format, and test everything
  - ship into the main branch

- push a new tag

  ```sh
  git town sync --all && git checkout main && git tag v1.3.4 && git push --tags
  ```

- create a new GitHub release for the new tag

- change the `v1` tag to point to the new release

  ```sh
  git tag -d v1 && git push origin :v1 && git tag v1 && git push --tags
  ```
