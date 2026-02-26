This page is for Kotahi developers.

## Setting up
First, [set up the environment, team tools, etc.](https://dev.coko.foundation/?path=/docs/home--page). Then set up Kotahi itself, following [README.md](https://gitlab.coko.foundation/kotahi/kotahi/-/blob/main/README.md), [FAQ.md](https://gitlab.coko.foundation/kotahi/kotahi/-/blob/main/FAQ.md) and [CONTRIBUTING.md](https://gitlab.coko.foundation/kotahi/kotahi/-/blob/main/CONTRIBUTING.md).

Getting a development environment up and running is the first main task. You should pay especial attention to the FAQ. Make sure linting is enabled and you understand **conventional commits**.

If anything's unclear or seems like it could be improved, please take notes: the things you notice with fresh eyes are valuable, and it's easy to stop noticing them once you become more familiar with the project. During your early days and weeks don't rush anything: we'd much prefer that you take your time, be curious, and do some sightseeing.

## Refactoring
If you see easy opportunities to improve code, take them. The best time to refactor is when you're already looking at a piece of code and have understood it.

## Building
Basic docker commands needed:
- `docker-compose up`: starts the current containers, or builds and starts them if they don't exist yet. This will do some degree of updates as code changes, but typically doesn't cope with newly-added packages.
- `docker-compose build`: builds new containers
- `docker-compose stop`: halts the current containers (they can be restarted)
- `docker-compose down`: CAUTION! Stops and _deletes_ the current containers. On dev instances, this includes the database!
- `docker system prune`: Old images and containers aren't automatically deleted, and can gobble a lot of storage over time. CAUTION! This deletes all images and containers _that aren't currently up and running_, so I make sure all containers are UP before I do this (unless I'm happy to lose the DB).

_Very occasionally_ I've found a need to `rm -r node_modules/` and `yarn install` before `docker-compose build`; usually only when removing libraries.

## Deployment
A separate Docker image must be built for every instance of Kotahi, so that environment variables can be baked in. Thus, to deploy, we usually build each instance on the server it is to be deployed on. With successive updates you'll need to `docker system prune` at some point, taking care not to delete any DB data. (We have plans to remedy this, so that pre-built docker images can be used from Dockerhub.)

## Tests
Our goal is to rely primarily on many small, fast unit tests, secondarily on Cypress integration tests covering major workflows, and also some manual testing. Currently we rely mainly on manual tests.

For any complex logic try to extract a well-named function that has no external dependencies (on DB, graphql, config, file system, etc.), and put it in a file that doesn't include such dependencies. This can then be easily unit tested.

## Storybook
We'd like to have all UI components storybooked. This can simplify development and manual testing, and helps impose a clear separation of concerns whereby _only_ the topmost React component deals with graphql and other external dependencies _and does no real layout_, and _all_ components beneath it are concerned purely with layout/UI.

## Technical notes
- [Query cache](Query cache)
- [Notifications](Notifications)
- [System startup sequence](System startup sequence)
- [Scheduled jobs](Scheduled jobs)
- [Making a release](Making a release)
- [Teams](Teams)
- [Archetypes](Archetypes) ('journal', 'prc', 'preprint1', 'preprint2')
- [Tasks](Tasks)
- [Publishing](Publishing)
- [DocMaps](DocMaps)
- [Improving document architecture](Improving document architecture)
- [Nested forms](Nested forms)
- [Common tasks](Common tasks)
- [How Flax works](How Flax works)
- [Statuses of manuscripts and other objects](Statuses of manuscripts and other objects)
- [Kotahi & XSweet](Kotahi & XSweet)