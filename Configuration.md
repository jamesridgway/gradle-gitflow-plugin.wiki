# Configuration
This page details the aspects of the plugin that can be configured

## Properties-based configuration
### Unreleased Version Template
This property configures the unreleased version format using freemarker configuration.

Property name:
```
gitflow.unreleasedVersionTemplate
```

Default value:
```
${major}.${minor}.${patch}.${commitsSinceLastTag}-${branch?replace("/", "_")}+sha.${commitId?substring(0,7)}${dirty?then(".dirty","")}
```