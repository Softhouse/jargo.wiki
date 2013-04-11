## Warnings/Errors in eclipse
### a maven-enforcer-plugin (goal ”enforce“) is ignored by m2e
  1. Use the quick-fix
    or
    1. Update m2e to at least 1.1
    2. Create a lifecycle-mapping-metadata.xml file as http://wiki.eclipse.org/M2E_plugin_execution_not_covered suggests
    3. Put the pluginExecutionFilter from http://stackoverflow.com/questions/13040788/how-to-elimate-the-maven-enforcer-plugin-goal-enforce-is-ignored-by-m2e-wa into it

### Plugin execution not covered by lifecycle configuration
If it's instrumentation: Just use the quick-fix to remove this error. This simply means that the code coverage levels won't be checked in eclipse.