# Introduction

This page is for describing "how our work works", i.e. the processes and procedures that help us manage our work efficiently.

# Work Item Types

All work items are logged as GitHub Issues.  We distinguish between the following types of work items.

## Tasks

Used for most things, e.g. for developing an evolution of the product or documenting something.  If during review or testing some rework is required in order to meet the ticket requirements then this work is done under the initial ticket (rather than raising a new bug ticket).

The User Story format can be used if helpful (as an X, I want Y, so that Z).

The [INVEST](https://en.wikipedia.org/wiki/INVEST_(mnemonic)) mnemonic criteria gives further guidance.

## Bugs

These are for raising issues that have been seen outside of the work being done on a particular task.

# Definition of Ready

The following criteria must be met before an item of work can start.

For both tasks and bugs:
* Ticket has been reviewed by the majority of the team

For tasks:
* Has sufficient verifiable acceptance criteria
* Has been estimated in terms of story points

For bugs:
* Has reproduction steps if possible
* Ideally is reproducible
* Has expected behaviour
* Has actual behaviour

# Definition of Done

For all software changes:
* Unit tested (100% coverage for new tickets)
* Automation tests added (where practical)
* Any relevant documentation updated

For all changes:
* Peer reviewed
* Independently reviewed as meeting the acceptance criteria