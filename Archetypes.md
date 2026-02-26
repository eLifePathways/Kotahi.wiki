Archetypes are a hangover of the old `INSTANCE_NAME` from the .env file that used to control many features. The possible archetypes are:
* `journal` (for traditional journal workflows with submissions, reviews, publishing)
* `prc` (publish/review/curate: for importing preprints from preprint servers and publishing reviews)
* `preprint1` (for reviewing preprints directly in the submission form, rather than using the normal review process -- currently used by elife but this is a hacky solution and we'd like to migrate them to the prc archetype)
* `preprint2` (was used by NCRC and now unused, I think.)
* `lab` (_currently being developed_ as a very stripped back flow.)

Unlike most configurations, the archetype is not configurable via the config manager. It is set for each group via the `.env` file like this:
```
INSTANCE_GROUPS=myjournal:journal,colab:prc,elife:preprint1,ncrc:preprint2
```

The archetype name for the current group is obtained throughout server and client via `config.instanceName` (the config coming from the config manager, _not_ from the `.env` via the config package). This value is used directly to switch certain features on or off, and also determines what configuration options are displayed in the config manager. In fact, we have four largely duplicated sections of the config schema (in `packages/client/app/components/component-config-manager/src/ui/schema.js`), one for each of the archetypes.
The config manager UI displays the archetype but doesn't allow it to be edited.

I don't like any of this. I think archetypes are an unnecessary extra layer of configuration, and everything they currently control should be relegated to settings in the config manager. `preprint1` and `preprint2` archetypes should probably be retired anyway, as they misuse the submission form to hold reviews. But `journal`, `prc` and `lab` don't seem to me to be on entirely different planets, and we could handle their differences through a few simple switches in the config manager.

One of the reasons archetypes are still seen as desirable is because they provide a simple mechanism for creating a new group with a preset configuration, working nicely out of the box for a typical journal or prc flow. I think a better approach to providing such presets would be via a config versioning system that comes prestocked with some factory preset configs for various workflows.