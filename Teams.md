Teams (in `teams` table) are currently limited to the following roles:
- Global teams: `admin`
- Teams belonging to a given group: `user`, `groupManager`
- Teams belonging to a given manuscript: `author`, `reviewer`, `editor`, `handlingEditor`, `seniorEditor` (and `collaborativeReviewer` will be added soon).

### Details of each role:
- `admin`: Allows configuration and user management across all groups.
- `user`: Contains all users who have ever logged into the group.
- `groupManager`: Gives a user privileges to configure the group, and perform many editorial and administrative activities in the group, administer users, etc., including accessing the Manuscripts page, which rank-and-file editors cannot.
- `author`: Authors of the manuscript.  **NOTE:** currently we treat the _last_ added author as the corresponding author, since we don't yet have a better way to distinguish the corresponding author. The corresponding author receives relevant notifications.
- `reviewer`: Reviewers of the manuscript.
- `editor`, `handlingEditor`, `seniorEditor`: these are almost identical, though I believe there are some notifications that only go to the `editor` role, not to the other two roles. Gives privileges to perform editorial tasks.
- We are currently introducing a `collaborativeReviewer` role, which gives access to a collaborative review. It will use the `status` field of `TeamMember`. This process is different enough to a standard review that it warranted a new role.

## Manuscript versions
Each _version_ of a manuscript is a Manuscript object and has its own set of teams. When creating a new version we duplicate the `author`, `editor`, `handlingEditor` and `seniorEditor` teams. Reviewers have to be reassigned.

## TeamMember `status` and `isShared`
These two fields are only used for reviewers (`status` will also be used for `collaborativeReviewer` role).
- `status`: one of `invited`, `accepted` (invitation was accepted), `rejected` (invitation was declined), `inProgress`, `completed`.
- `isShared`: 'Shared' reviews, once submitted, are made visible to all other reviewers, who can see them while writing their own review. The requirements for this feature have changed over time: originally, only other reviewers who also had `isShared` set to true could see 'shared' reviews.

## Author invitations and reviewer invitations
The invitation process is a means of adding someone (including people who are not yet registered users) to the author team for a manuscript. The process is:
- Add an entry to the `invitations` table
- Send an email notification to the person, containing links to accept or decline the invitation
- The decline page doesn't require login. To prevent accidental declines through email clients preloading the page, an extra button press is required to decline.
- The accept link will redirect to ORCID login with the invitation token embedded in the callback param.
- After successful login the invitation token is used to retrieve the invitation and assign the user as a member of the appropriate team.

Note: we intentionally don't require that the email the invitation was sent to is the same as the email chosen for the user account.

I'm not entirely happy with the complexity of allowing invitations to be sent to non-users. It was a historical choice to _not_ create a new user object for someone who had never logged into kotahi, but I feel now that may have been the wrong choice, as it complicates invitations and team assignments. One alternative is to create a `Person` model, which could hold both users and non-users. This would also be nice in that we could keep the `User` model lightweight rather than adding lots of data to it: new requirements are coming in to provide a dynamic form for person information such as affiliations, job roles, etc., and this will be a lot to add to the `User` object...