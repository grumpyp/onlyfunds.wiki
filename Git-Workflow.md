### Proposed Git guidelines

- No pushes directly to the `master` branch
- Every change is done in its own separate branch
    - Feature
        - Prefix the branch with `feature/{INSERT_MEANINGFUL_DESCRIPTIVE_NAME}`
    - Bug
        - Prefix the branch with `bug/{INSERT_MEANINGFUL_DESCRIPTIVE_NAME}`
- Every change requires the creation of a pull-request (PR)
    - Said PR must be reviewed and approved by at least 1 other team member.
    - Once approved, it can then be merged onto `master`