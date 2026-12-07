# Changelog

## 4.0.0

Release for **Alfresco Content Services 25.3+** (Java 17). Breaking relative to the
historical 2.x line that targeted much older Alfresco versions.

### Platform and packaging
- Built against ACS Community packaging **25.3.0** and Alfresco SDK **4.12**
- Java **17** for compile and runtime
- AMP assembly via `maven-assembly-plugin` + Alfresco Maven Plugin
- Logging migrated to **Log4j2**
- Web UI assets updated (jQuery 3.7.1, jQuery UI 1.13.3)
- CI moved from Travis to **GitHub Actions** (`master` / `main` / `25.x`)

### Import behaviour
- **Legacy date parsing** in map-based metadata loaders for values commonly produced by
  alfresco-bulk-export: `yyyy-MM-dd HH:mm:ss`, `yyyy-MM-dd`, and `NOW` (in addition to ISO-8601)
- **ContentPropertyRestrictionInterceptor** compatibility: string `cm:content` / `d:content`
  entries in metadata are skipped; content is streamed with `ContentService`. In-place
  `ContentData` remains allowed via module whitelist of `BatchImporterImpl`
- **Preserve Node UUIDs**: optional `preserveNodeUuids` (UI checkbox / initiate parameter)
  uses `sys:node-uuid` at `createNode` time (ACP-style). Only for newly created nodes;
  destination UUID collisions fail clearly

### Artifact
- Module / Maven version: **4.0.0**
- AMP: `alfresco-bulk-import-4.0.0.amp`
