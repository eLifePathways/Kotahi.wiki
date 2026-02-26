## Deploy to kotahidev
```
ssh -l root -i ~/.ssh/id_rsa -p 42636 kotahidev.cloud68.co
cd /opt/kotahi
docker ps
```
Check that the containers are up, then do a docker prune, since it doesn't take that many builds to exhaust hard drive space.
```
docker system prune
git pull
```
At this point `git pull` may fail if `docker-compose.production.yml` has changed in the repo, because on kotahidev we have the following manually added to the end of `docker-compose.production.yml`:
```yaml
networks:
  default:
    name: kotahi
    driver: bridge
    ipam:
      config:
        - subnet: 172.18.0.0/16
```
If the pull fails, we need to reset this file to HEAD (`git checkout HEAD -- docker-compose.production.yml`), redo the git pull, and then edit `docker-compose.production.yml` to re-add the segment above.
Then:
```
docker-compose down
docker-compose -f docker-compose.production.yml --env-file .env build && docker-compose -f docker-compose.production.yml --env-file .env up -d
```

## Test Flax locally
Build a local flax image like this:
```
docker build -t flax-local-image .
```
Update Kotahi’s `docker-compose.yml` like this:
```
  kotahi-flax-site:
    image: flax-local-image
```

## Save new Flax image to dockerhub
Tag the flax repo with the new version number, e.g. `0.2.34`. 
```
docker login
```
Provide credentials: Username `cokoci`, ask someone for the password. Now build and push both the numbered version and “latest”.
```
docker build -t cokoapps/kotahi-flax:0.2.34 .
docker push cokoapps/kotahi-flax:0.2.34
docker build -t cokoapps/kotahi-flax:latest .
docker push cokoapps/kotahi-flax:latest
```
Update Kotahi’s `docker-compose.yml` and `docker-compose.production.yml` to use the new flax version.

## Run the CI pipeline locally
```
docker build -t kotahi-ci -f Dockerfile-ci .
docker run --rm -v $(pwd):/home/node/app kotahi-ci /bin/sh -c "cd /home/node/app && yarn lint:js"
```

## Restore DB dump to local for testing
Edit dump files with VSCode. Most other editors won’t manage such a large file.
- Insert the following lines at the start of the dump:
```sql
DROP SCHEMA IF EXISTS pgboss CASCADE;
drop schema if exists public cascade;
create schema public;
alter schema public owner to kotahidev; -- or whatever DB user is configured
```
- If the owner in the dump (e.g. kotahi_user) is not your configured DB user (e.g. kotahidev), replace all `kotahi_user` with `kotahidev`.
- Replace all `EXECUTE FUNCTION` with `EXECUTE PROCEDURE`.
- Modify your `.env` file to specify the appropriate `INSTANCE_GROUPS`. You can figure these out from examining the `groups` and `configs` tables. Search for `COPY public.groups` and `COPY public.configs`.
- Restart the instance.
- Apply the dump:
```
docker cp <dumpPath> kotahi-db-1:/dump20240411.sql
docker exec -it kotahi-db-1 /bin/bash
psql -U kotahidev -d kotahidev < /dump20240411.sql
```
- You may still get an error for the command “SET default_table_access_method = heap;”, but this causes no problems.
- You won’t have a user account yet. Log in and choose an email address e.g. “a@a.co”, then inside the kotahi-db-1 container:
```
psql -U kotahidev -d kotahidev
insert into team_members (id, team_id, user_id) select gen_random_uuid(), teams.id, users.id from teams, users where teams.role='admin' and users.email='a@a.co' limit 1;
```
You should now be an admin.

## Enable db logging on a development instance
Edit `postgresql.conf`:
```
docker exec -it kotahi-db-1 vi /var/lib/postgresql/data/postgresql.conf
```
Insert the line
```
shared_preload_libraries = 'pg_stat_statements'
```
(In `vi`, press `i` to enter insertion mode where you can modify the text; press `Esc` when finished, then `:wq` and `Enter` to write and quit.)

Restart docker containers. Then:
```
docker exec -it kotahi-db-1 psql -U kotahidev -d kotahidev -c "CREATE EXTENSION IF NOT EXISTS pg_stat_statements;"
docker exec -it kotahi-db-1 /bin/bash
psql -U kotahidev -d kotahidev
```
You can now query the stats like this:
```
SELECT query, total_time, calls, rows, shared_blks_hit, shared_blks_read FROM pg_stat_statements ORDER BY total_time DESC;
```
Or reset the stats using
```
SELECT pg_stat_statements_reset();
```