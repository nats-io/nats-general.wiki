## Issue and PR labels

To keep track of the state of issues and PRs, we use [Waffle](http://waffle.io/nats-io/roadmap) with a simple set of columns/labels. The following are currently in use:

<dl>
  <dt><a href="https://github.com/nats-io/roadmap/issues?q=is%3Aopen+-label%3Aidea+-label%3AReady+-label%3A%22In+Progress%22+-label%3A%22Pending%22">Inbox</a></dt>
  <dd>Issues that are not triaged. This can be considered a pseudo-label, in that if an issue has no label, it hasn't been triaged.</dd>

  <dt><a href="https://github.com/nats-io/roadmap/labels/pending">Pending</a></dt>
  <dd>If an issue requires further clarification or is blocked on an unresolved dependency, this label should be used.</dd>

  <dt><a href="https://github.com/nats-io/roadmap/labels/idea">Ideas</a></dt>
  <dd>Issues we're considering for the future.</dd>

  <dt><a href="https://github.com/nats-io/roadmap/labels/planned">Planned</a></dt>
  <dd>Issues marked with this label have been selected for implementation, and are sufficiently well-defined to do so. In Waffle, we order the associated cards in this column in priority order from top to bottom.</dd>

  <dt><a href="https://github.com/nats-io/roadmap/labels/Sprint:Design">Sprint:Design</a></dt>
  <dd>Issues marked with this label are being worked (designed) in the current sprint.</dd>

  <dt><a href="https://github.com/nats-io/roadmap/labels/Sprint:Code">Sprint:Code</a></dt>
  <dd>Issues marked with this label are being worked in the current sprint. All required information should be available and design details have been worked out.</dd>

  <dt><a href="https://github.com/nats-io/roadmap/labels/Sprint:Test">Sprint:Test</a></dt>
  <dd>Issues marked with this label are code-complete and being tested in the current sprint.</dd>

  <dt><a href="https://github.com/nats-io/roadmap/labels/In%20Progress">In Progress</a></dt>
  <dd>The issue or PR is being actively worked on by the assignee.</dd>

  <dt><a href="https://github.com/nats-io/roadmap/labels/waffle:needs%20review">Needs Review</a></dt>
  <dd>The PR is awaiting review/approval by the Maintainer(s). This label is automatically assigned by a webhook when a Pull Request is submitted, and removed once it is merged.</dd>

  <dt><a href="https://github.com/nats-io/roadmap/labels/issues?q=is%3Aclosed">Done</a></dt>
  <dd>Issues marked with this label are complete. This can be considered a pseudo-label, in that if it is closed, it is considered "Done".</dd>
</dl>

If an issue or PR is not labeled correctly or you believe it is not in the right state, please contact a maintainer to fix the problem.

## Milestones

Issues and PRs should be assigned to relevant milestones. If an issue or PR is assigned a milestone, it should be available by that date (if the milestone has one). Depending on level of effort, items may be shuffled in or out of milestones. Issues or PRs that don't have a milestone are considered unscheduled. Typically, "Sprint" and "In Progress" issues should have a milestone.