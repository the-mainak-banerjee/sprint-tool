# Founding Sprint problem board

A board where teams claim the problems they want to solve. One team per problem.

This is a front-end prototype: open `index.html` in a browser to try it. Data is in memory and resets on refresh.

## What the live version needs

- Google sign-in. A person's verified email decides their team.
- Anyone can view. Only listed emails can claim or add problems.
- A team can claim only open problems, and only for itself. Organisers can assign a problem to any team.
- Only the team that claimed a problem, or an organiser, can release it.
- If two teams claim the same problem at once, only the first one gets it.
- These rules must be checked on the server, not just by hiding buttons.
- Emails must never be visible to anyone except organisers.

The developer notes, including the data to store, are at the top of the script in `index.html`.

## Before launch

- [ ] Remove the prototype bar at the top, along with the `as` code in the script that fills it
- [ ] Remove the sample claims, problem W1, emails (`ROSTER` and `db.people`) and activity log
- [ ] Remove the automatic sign-in at the end of the script (`me = db.people[0]`)
- [ ] Replace every `[X]` in the problems with the real number
