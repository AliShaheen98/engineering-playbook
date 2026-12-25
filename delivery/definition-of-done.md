# Definition of Done

"Done" means a user could rely on it. Code that works on one laptop is not done.

## Every Change

- [ ] Acceptance criteria are met and demonstrated
- [ ] Automated tests cover the new behavior and its main failure case
- [ ] The full test suite and static checks pass
- [ ] Code is reviewed and approved by someone other than the author
- [ ] No secrets, debug output, or unexplained commented-out code
- [ ] User-facing errors are understandable
- [ ] Documentation is updated where behavior or setup changed

## Additionally, When Relevant

| The change touches | Also required |
|---|---|
| Authentication, permissions, or personal data | [Secure delivery checklist](../security/secure-delivery-checklist.md) |
| Database schema | Migration tested on realistic data, with a rollback plan |
| Public API | Contract updated and consumers informed |
| User interface | Checked on small screens, by keyboard, and in empty and error states |
| Mobile application | Tested on a real device and with a poor connection |

## Release

- [ ] Deployed to a production-like environment and checked there
- [ ] Rollback steps are known before release starts
- [ ] Errors are visible to the team after release
- [ ] The person who asked for the change has seen it working

## Exceptions

Skipping an item is sometimes right. Record what was skipped, why, who agreed, and when it will be completed.
