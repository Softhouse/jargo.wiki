If you get "a maven-enforcer-plugin (goal ”enforce“) is ignored by m2e” warning in eclipse:

1. Update m2e to at least 1.1
2. Create a lifecycle-mapping-metadata.xml file as http://wiki.eclipse.org/M2E_plugin_execution_not_covered suggests
3. Put the pluginExecutionFilter from http://stackoverflow.com/questions/13040788/how-to-elimate-the-maven-enforcer-plugin-goal-enforce-is-ignored-by-m2e-wa into it