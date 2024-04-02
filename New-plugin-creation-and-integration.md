This page is supposed to summarise steps needed to create and integrate a new plugin.

1. Author of the plugin needs to register it in [plugin-registry](https://github.com/coreruleset/plugin-registry) repository by doing a pull request.
2. Author of the plugin needs to open a new issue in [coreruleset](https://github.com/coreruleset/coreruleset) repository with a link to pull request from step 1 and complete description of a new plugin for review purposes. Review will be done on the next issue meeting.
3. Someone with sufficient permissions (@coreruleset/plugin-admins) will create a new repository and give full access to it to the author of the new plugin.
4. Author of the new plugin can start development (see notes below).
5. After the plugin is complete and review is done, pull reguest from the first step will be merged.
6. Add plugin to list of plugins in documentation (`content/configuring/plugins.md`)

Notes for plugin developers:
1. See [dummy-plugin](https://github.com/coreruleset/dummy-plugin) repository and read everything.
2. You can do commits directly into repository dedicated for your plugin.
3. Use `LICENSE` file from [dummy-plugin](https://github.com/coreruleset/dummy-plugin).
4. Don't forget to create at least `CONTRIBUTORS.md`, `INSTALL` and `README.md` files.
5. Write basic **tests** for your plugin, if it is _exceptions based_ (e.g. removes rules from CRS). Learn how tests will be executed using our [github action](https://github.com/coreruleset/crs-plugin-test-action?tab=readme-ov-file#crs-plugin-test-github-action) also.