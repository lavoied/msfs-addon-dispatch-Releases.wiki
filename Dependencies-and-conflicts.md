# Dependencies and Conflicts

Tell Dispatch which add-ons must load together and which are alternatives. Use the publisher's requirements when defining rules.

## Define a Rule

1. Select an add-on and open **Details → Edit**.
2. Find **Dependencies and conflicts**.
3. Search for another library add-on under **Requires** or **Incompatible with** and add it.
4. Save your changes. Rules apply on the next activation change.

| Relationship | Meaning |
| --- | --- |
| **Requires** | This add-on needs the listed packages. |
| **Used by** | Other add-ons depend on this package. |
| **Incompatible with** | These add-ons must not be active together. |

## What Happens During Activation?

- Required packages activate automatically and show **Auto**.
- An automatic dependency turns off when no active add-on needs it. Choose **Keep active independently** to retain it.
- Shared dependencies remain active while they are needed.
- Switching to an incompatible alternative requires confirmation.
- Missing dependencies, circular rules and incompatible preset members block the operation.

Use [Dependency Analyzer](https://github.com/lavoied/msfs-addon-dispatch-Releases/wiki/Dependency-analyzer) to find and correct rule or preset issues.
