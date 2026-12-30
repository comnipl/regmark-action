# regmark actions

The repository owner needs an invitation to use regmark. Install the
`regmark-dev` GitHub App, select your repository and run these steps on branch pushes.
Replace both `<sha>` placeholders with the same full commit SHA from this
repository. The runner supplies Node.js. Replace the capture command and
directory with your project's own.

```yaml
on: push
permissions:
  contents: read
  id-token: write
jobs:
  capture:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1
        with:
          fetch-depth: 0
          persist-credentials: false
      - uses: comnipl/regmark-action/start@<sha>
      - run: ./capture-screenshots
      - uses: comnipl/regmark-action/upload@<sha>
        with:
          path: screenshots
```

Before making `regmark` a required check on the default branch, follow these steps.

1. Run the workflow on the default branch and wait for the first capture to
   reach `ready`. A missing baseline can leave a pull request at `baseline_unknown`.
2. Update any open pull requests that branched off before that capture by
   merging or rebasing onto the captured commit.
3. Get a successful `regmark` check on a pull request. The default branch
   itself doesn't get a check. Within seven days, select `regmark` from the
   `regmark-dev` GitHub App as a required check in your branch protection settings.

Start announces the capture. Its post step reports an interrupted upload.
Both actions expose `result`, `build-id` and `duration-ms`.

## Recovery workflow

```yaml
# Save as .github/workflows/regmark-recovery.yml on your default branch.
# Replace <sha> with the regmark-action commit used by your push workflow.
# For another attempt, create a new request and select Run workflow with its new ID.
name: Recover a regmark capture
on:
  workflow_dispatch:
    inputs:
      recovery:
        description: One-time recovery request ID from regmark
        type: string
        required: true

permissions:
  contents: read
  id-token: write

jobs:
  recover:
    runs-on: ubuntu-latest
    steps:
      - id: target
        uses: comnipl/regmark-action/recovery@<sha>
        with:
          recovery: ${{ inputs.recovery }}
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7
        with:
          ref: ${{ steps.target.outputs.sha }}
          fetch-depth: 0
          persist-credentials: false
      - uses: comnipl/regmark-action/start@<sha>
        with:
          recovery: ${{ inputs.recovery }}
      # Use the same setup, capture command and PNG directory as your push workflow.
      - run: npm ci
      - run: npm run test:vrt
      - uses: comnipl/regmark-action/upload@<sha>
        with:
          recovery: ${{ inputs.recovery }}
          path: __screenshots__

```
