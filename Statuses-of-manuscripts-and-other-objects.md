Statuses for `manuscripts`, `team_members` and `tasks` are stored as strings.
`invitations` are stored as an [enum](https://github.com/eLifePathways/Kotahi/blob/main/packages/server/models/invitation/migrations/1647493905-invitations.sql#L4), which is better. 

## Manuscripts
The set of possible values can be found [here](https://github.com/eLifePathways/Kotahi/blob/main/packages/client/app/components/component-manuscripts-table/src/util/specialColumnProps.js#L95). As you can see from that code, some statuses apply to some archetypes only.
- `new` (displayed as "Unsubmitted")
- `submitted`
- `accepted`: (an editorial decision was made to approve the article)
- `evaluated`
- `rejected`: 
- `revise`
- `revising`
- `published`
- `assigned` (for author proofing)
- `inProgress` (for author proofing)
- `completed` (for author proofing)

The status displayed to the user _may not be the same_ as the status in data: see [this logic](https://github.com/eLifePathways/Kotahi/blob/main/packages/client/app/components/shared/Badge.js#L43), which forces a label of "Published" for `accepted` or `evaluated` status, _if_ the manuscript has also been published (`manuscript.published` date field is not null). This is because a manuscript can potentially go through extra rounds of review and return to `accepted` or `evaluated` status after it's already published. This is a design flaw: "published" doesn't make sense as a status, since there are many different publishing targets and we may publish to one but not others. We need a finer-grained storage of publishing state, and it should be separate from `status`.

Manuscripts can also have `submission.$customStatus`. If this is included as a column in the manuscripts table, the custom status appears as a badge that can be changed via a dropdown. This is to support arbitrary workflows with user-defined statuses. This has no bearing on `status`.

## Team members
`team_members.status` is only used in teams where role='reviewer' or role='collaborativeReviewer'.
- `invited`
- `accepted` (the invitation to review was accepted)
- `rejected` (the invitation to review was declined)
- `inProgress`
- `completed`

## Invitations
Unfortunately, these don't use the same string values as `team_members.status`!
- `UNANSWERED` (equivalent of `invited` in `team_members.status`)
- `ACCEPTED`
- `REJECTED` (the invite to become an author or reviewer was declined)

## Tasks
Statuses are listed [here](https://github.com/eLifePathways/Kotahi/blob/main/packages/client/app/components/component-task-manager/src/DueDateField.js#L63) and redundantly also listed in a few other places. One of the statuses, `START`, is I think unused.

These statuses can be a bit confusing, because they are used for both statuses and actions. As statuses they are labelled:
- NOT_STARTED: 'Not started',
- IN_PROGRESS: 'In progress',
- PAUSED: 'Paused',
- DONE: 'Done',
As actions they are labelled:
- NOT_STARTED: 'Start',
- IN_PROGRESS: 'Continue',
- PAUSED: 'Pause',
- DONE: 'Done', (this actually refers to the action "mark as Done", and happens to have the same value as the status label)
