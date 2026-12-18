# Functional requirements

Active requirements describe behavior in the current scope. Each record identifies accepted behavior and details still under review.

## Active

| FR | Title | Components |
| --- | --- | --- |
| [FR-001](fr/FR-001.md) | Reproduce a defect | Local workspace |
| [FR-002](fr/FR-002.md) | Check a repair | Local workspace |
| [FR-003](fr/FR-003.md) | Verify a submission in the background | Web application, VS Code extension, verification worker |
| [FR-004](fr/FR-004.md) | Open an assignment in VS Code | Gym API, VS Code workspace extension |
| [FR-005](fr/FR-005.md) | Submit saved files from VS Code | VS Code workspace extension, Gym API |
| [FR-006](fr/FR-006.md) | Author an exercise in VS Code | VS Code workspace extension, Gym API |
| [FR-007](fr/FR-007.md) | Keep assignments on the published revision | Gym API, VS Code workspace extension, verification worker |
| [FR-008](fr/FR-008.md) | Restrict exercise access to assignments | Gym API, web application, VS Code extension |
| [FR-009](fr/FR-009.md) | Keep attempts tied to assignments | Gym API, web application, VS Code extension |
| [FR-010](fr/FR-010.md) | Create and validate exercises locally | Exercise specification, template, agent instructions and local validator |
| [FR-011](fr/FR-011.md) | Prepare a multi-file Python exercise | VS Code workspace extension, local validator, publication service, verification worker |
| [FR-012](fr/FR-012.md) | Limit solution uploads | VS Code workspace extension, Gym API |
| [FR-013](fr/FR-013.md) | Allow repeated submissions with a cooldown | Gym API, VS Code workspace extension |
| [FR-014](fr/FR-014.md) | Make deadlines optional and accept late submissions | Gym API, student and teacher views |
| [FR-015](fr/FR-015.md) | Export assignment results as CSV | Gym API, teacher web interface |
| [FR-016](fr/FR-016.md) | Register and join a group without email | Gym API, web application, administrator CLI |
| [FR-017](fr/FR-017.md) | Administer accounts through the CLI | Administrator CLI, account management use cases |
| [FR-018](fr/FR-018.md) | Sign in to VS Code through the browser | VS Code extension, Gym web application, Gym API |
| [FR-019](fr/FR-019.md) | Create an assignment for one group | Gym API, teacher web interface |
| [FR-020](fr/FR-020.md) | Initialize lab data on first deployment | Local Gym instance, deployment script, administrator CLI |
| [FR-021](fr/FR-021.md) | Schedule verification work on one VM | Gym API, verification worker |
| [FR-022](fr/FR-022.md) | Give hidden-test feedback without disclosing details | Web application, VS Code extension, verification worker |
| [FR-023](fr/FR-023.md) | End a check that exceeds a resource limit | Web application, VS Code extension, verification worker |
| [FR-024](fr/FR-024.md) | Retry an infrastructure failure once and ignore duplicate deliveries | Web application, VS Code extension, verification worker |
| [FR-025](fr/FR-025.md) | Report a verification error with a reference ID | Web application, VS Code extension, verification worker |
| [FR-026](fr/FR-026.md) | Confirm hidden-test labels before publication | VS Code workspace extension, Gym API |
| [FR-027](fr/FR-027.md) | Validate an exercise before publication | VS Code workspace extension, local validator, Gym API, verification worker |
| [FR-028](fr/FR-028.md) | Offer optional sample data with `./lab seed` | Deployment script, administrator CLI |
| [FR-029](fr/FR-029.md) | Inspect submitted files for an assignment | Gym API, teacher web interface |
| [FR-030](fr/FR-030.md) | Recover an interrupted submission and follow its attempt | VS Code workspace extension, Gym API |
| [FR-031](fr/FR-031.md) | Manage invitation codes and removals | Gym API, web application |

## Inactive

| FR | Title | Reason | Successor |
| --- | --- | --- | --- |
