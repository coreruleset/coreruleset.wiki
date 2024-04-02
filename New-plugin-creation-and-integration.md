This page is supposed to summarise steps needed to create and integrate a new plugin.

### 📖 Plugin developers

1. Read all the documentation in the template plugin repository at https://github.com/coreruleset/template-plugin.
1. You can create your plugin starting directly from our template [here](https://github.com/new?template_name=template-plugin&template_owner=coreruleset).
1. Start doing commits directly into your repository created from the plugin template.
1. Use only the `LICENSE` file from https://github.com/coreruleset/template-plugin/blob/main/LICENSE.
1. Don't forget to create at least `CONTRIBUTORS.md`, `INSTALL` and `README.md` files.
1. Write basic **tests** for your plugin, if it is _exceptions based_ (e.g. removes rules from CRS). If you are adding a new Lua based plugin, tests can be a little tricky for now. Learn how tests will be executed using our [github action](https://github.com/coreruleset/crs-plugin-test-action?tab=readme-ov-file#crs-plugin-test-github-action) also.

### 🚀 Publishing your plugin

1. First you need to register it in [plugin-registry](https://github.com/coreruleset/plugin-registry) repository by doing a pull request.
1. Then open a new issue in [coreruleset](https://github.com/coreruleset/coreruleset) repository with a link to pull request from step 1 and complete description of a new plugin for review purposes. Review will be done on the next issue meeting.
1. Someone with sufficient permissions (@coreruleset/plugin-admins) will create a new empty repository and give you full access. You should be able to update the git origin of your plugin to this new repository.
1. After the plugin is complete and review is done, pull reguest from the first step will be merged.
1. Add plugin to list of plugins in documentation (`content/configuring/plugins.md`)