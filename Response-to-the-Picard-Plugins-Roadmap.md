The following are comments by `rdswift` in response to the questions included in the [Picard Plugins Roadmap](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md).


## [Open Questions & How to Resolve](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#open-questions--how-to-resolve)

### [Q1: Should install/uninstall hooks exist?](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#q1-should-installuninstall-hooks-exist)

I concur with the 'No' recommendation for the reasons outlined in the rationale provided.

### [Q2: Is TOML the right format for MANIFEST?](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#q2-is-toml-the-right-format-for-manifest)

This decision is already closed.

### [Q3: Localization - how should plugins provide translations?](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#q3-localization---how-should-plugins-provide-translations)

I concur with the recommendation to use JSON-based translations.

I also support the recommendations with respect to plurals:

1. Use babel library for plural rules (add to dependencies)
2. Support nested dict format for plurals in JSON
3. Document plural forms in plugin dev guide
4. Configure Weblate to handle plural forms

I agree with the decision presented that "JSON + Weblate is the recommended solution for plugin translations."

Perhaps the final plugin developer documentation could contain links to information pertaining to setup and use of a weblate server to help facilitate the process for plugins not managed by Picard, and ultimately provide more user-friendly plugins.

### [Q4: Plugin life cycle details?](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#q4-plugin-life-cycle-details)

I support the minimal state machine as presented.

### [Q5: Blacklisting plugins?](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#q5-blacklisting-plugins)

This decision is already closed.

### [Q6: Categorization and Trust Levels (PW-12)?](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#q6-categorization-and-trust-levels-pw-12)

This decision is already closed.

This may seem a bit harsh, but should we also include provision for blacklisting a GitHub account in addition to being able to blacklist specific plugins?  This could perhaps be a different trust level ('blacklisted').

### [Q7: Extra data files API?](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#q7-extra-data-files-api)

This decision is already closed.

### [Q8: Additional extension points?](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#q8-additional-extension-points)

I support the decision of using a reactive approach.

### [Q9: ZIP plugin support?](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#q9-zip-plugin-support)

I concur with the 'No' recommendation for the reasons outlined in the rationale provided.

### [Q10: Manifest field inconsistencies?](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#q10-manifest-field-inconsistencies)

I concur with the recommendation to use a single string for the reasons outlined in the rationale provided.

### [Q11: Multi-lingual name field?](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#q11-multi-lingual-name-field)

I concur with the recommendation to use a single string for the name, based on the reasons outlined in the rationale provided.

### [Q12: Legacy plugin coexistence?](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#q12-legacy-plugin-coexistence)

This decision is already closed.


## [Open Questions Requiring Decisions](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#%EF%B8%8F-open-questions-requiring-decisions)

### [1. Plural Forms Implementation](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#1-plural-forms-implementation)

I agree with the recommendation to use babel.

### [2. Plugin Directory Name Derivation](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#2-plugin-directory-name-derivation)

I agree with the recommendation to use the plugin ID from MANIFEST after clone, with the fallback to use URL basename.

### [3. Plugin Update Notifications](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#3-plugin-update-notifications)

I agree with the recommendation to initially do manually checking only (for Phase 1) and ultimately implement automatic checking during startup (Phase 4).

I suggest that there be a menu item, either from the main menu or on the "Plugins" option page, to always allow initiation of a manual update check.  I also recommend that the option setting to disable the automatic checking during startup, which exists in the current release of Picard, be retained.

Another option might be to automatically perform the update check (if enabled) in the background, and display a notice (possibly right-justified on the same line as the main menu bar) indicating that an update is available.  This would allow checking to take place without significantly impacting the startup UI.  This is the approach that some other applications take (e.g. Calibre).

I also suggest that a user setting regarding optional notification of pre-release versions could be included, similar to the setting regarding update checking for Picard itself.  Unfortunately, this might not be 100% reliable if the plugin author doesn't use a standard versioning scheme.  There is also a consideration if this should be applied globally, or to individual plugins (or plugin authors).

### [4. Plugin Configuration Cleanup](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#4-plugin-configuration-cleanup)

I suggest a combination of options C and D.  The process would allow the user to delete the configuration immediately by prompting upon uninstall, and allow for later deletion if the user changes their mind about their decision to keep the configuration during the uninstall.

### [5. Plugin Dependencies](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#5-plugin-dependencies)

I agree with the recommendation to not allow / support dependencies between plugins.  Generally speaking, I believe that plugins should be stand-alone.  This could be revisited if a sufficiently compelling use case were presented, where a significant amount of code introduces functionality in one plugin that could be used in other plugins.

### [6. Plugin Sandboxing / Security](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#6-plugin-sandboxing--security)

I agree with the recommendation to use a trust-based approach, based on the rationale and security model information provided.

### [7. Plugin Versioning in Registry](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#7-plugin-versioning-in-registry)

I agree with the recommendation to use the Git-based approach only, and not to track versions in the registry.

### [8. Plugin Disable vs Unload](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#8-plugin-disable-vs-unload)

I agree with the recommendation to keep the plugin loaded (during the current session) but de-register the hooks.

### [9. Weblate Project Structure](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#9-weblate-project-structure)

I agree with the recommendation of one component per plugin.

I assume that the interaction with Weblate will be through the `master` branch of the plugin.  Will this cause a problem of translations not being made available to a version identified via a tag (as per the versioning plan) when provided as commits by Weblate after the tag has been set on a commit in the branch?  Will a new version tag need to be assigned to pick up the updated translations?

### [10. Plugin Testing / CI](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#10-plugin-testing--ci)

I agree with the recommendation that tests should be required for Picard Team plugins only.

The plugin developer documentation should strongly encourage that tests be included for all plugins, and outline how the tests are to be included.

### [11. Plugin Metrics / Analytics](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#11-plugin-metrics--analytics)

I agree that, if the decision at some point is to support metrics, this should be "opt-in" and anonymous as outlined in Option B.

I believe that metrics could be useful for determining priority of support requests for plugins.  I have often wondered how often some of my plugins are used, and this could provide some insight.

If metrics were supported, I assume that the information would be collected via an API on `picard.metabrainz.org` rather than sending to individual plugin APIs.  How do you envision the information being presented or used?  Would the information for a specific plugin be made available to the plugin author?

### [12. Plugin Rollback](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#12-plugin-rollback)

I agree with the recommendation to use the Git history.

In addition to specifying a commit ID, we may want to also support specifying a version tag.  This might make it easier for the average user to roll back to a previous version.


## [Questions for Future Consideration](https://github.com/zas/picard/blob/plugins_roadmap/PLUGINS_ROADMAP.md#-questions-for-future-consideration)

### Plugin marketplace UI - Should there be a web-based plugin browser?

My short answer to this is "Yes", even though it may require significant curation effort depending on the extent of the plugins included.  I believe that there is significant value in users being able to access a list of available plugins from a common site, especially if they can filter by category and/or plugin author, and search within the plugin descriptions.

I'm not clear on the process for requesting a plugin to be included in the official registry maintained and served via the API.  Is the process documented somewhere?  I assume that it is based upon the submission of a plugin MANIFEST for consideration, and that all such requests need to be vetted and approved by an appropriate member of the Picard team.

If the plugin browser is only displaying information for plugins in the registry, then the system can be automated to use the information provided via the registry item manifests (or a database built from the manifest information), and serve the pages based upon the results of API queries.  In this case, the plugin browser could (and should) be served from the `picard.musicbrainz.org` domain.

If the plugin browser is intended to also include plugins not included in the registry, then the complexity (and curation effort) increases significantly.

A rudimetary list of plugins not included in the official plugin list is currently available on a [Picard Resources](https://wiki.musicbrainz.org/Picard_Resources) page in the MusicBrainz Wiki.  My recommendation is to continue using the Wiki for this purpose, curated by the users, which would allow rudimentary discovery of the "unofficial" unregistered plugins.  The full "plugin browser" experience would be reserved for registered plugins.

### Plugin ratings/reviews - Allow users to rate plugins?

This is a nice idea, but I fear that the effort required to implement and maintain such a system would exceed the value provided.  Perhaps this concern is unfounded, and it might be something managed fairly easily through the use of CritiqueBrainz.

### Plugin screenshots - Show screenshots in registry?

From what I see currently, most plugins provide some sort of metadata addition or manipulation and don't really have displays suitable for capturing in a screenshot.

If the manifest contains a "User Guide URL", perhaps the registry could contain a link to the user guide.

### Plugin changelogs - Standardized changelog format?

Are we managing / displaying (or planning to manage / display) a changelog for each plugin?  I'm as guilty as anyone for not properly maintaining a log of my changes, and I've gotten even worse since managing my work using Git.

Accommodating plugin changelogs is a good idea, and if that happens it would be better to have a standardized format from which to work.

### Plugin search ranking - How to rank search results?

That depends on what information is available.  Perhaps something like:
1. keywords matched
2. level of trust
3. user rating (if available)
4. usage / installed metrics (if available)

### Plugin recommendations - Suggest plugins based on usage?

Perhaps suggestions could be based on a combination of user rating and usage / installation metrics if they are available.

### Plugin bundles - Install multiple related plugins at once?

Nice idea, but we would have to come up with some way to identify the bundles.  Perhaps the bundles could be simple lists like a `requirements.txt` file, and could be curated by the users?

### Plugin API versioning - How to handle API changes gracefully?

I don't currently have any useful input on this item.

### Plugin hot reload - Reload plugins without restarting Picard?

Yes.  I can see this being used in conjunction with option profiles.

### Plugin profiling - Help developers optimize plugin performance?

Optimizing plugin performace ultimately helps optimize overall Picard performance, so I think this is a worthwhile idea.  I'm just unsure how this would be implemented.
