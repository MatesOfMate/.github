CHANGELOG
=========

0.8.0
-----

 * Remove `INSTRUCTIONS.md` and the `extra.ai-mate.instructions` key, which symfony/ai-mate no longer reads. The guidance lives in the skills

0.7.3
-----

 * Support symfony/ai-mate 0.15

0.7.2
-----

 * Support symfony/ai-mate 1.0.0-BETA1

0.7.1
-----

 * Support symfony/ai-mate 0.14

0.7.0
-----

 * Group reported changes by the Rector rule that produced them, with the diffs reachable through a new `rector-run-detail` tool by run id
 * Add a `rector-refactoring` skill covering the inspect, preview, apply order and result interpretation
 * Support symfony/ai-mate 0.13
 * Replace the `#[McpTool]` attribute with Mate's native `#[MateTool]`
 * Drop the `#[Schema]` parameter attributes and MCP tool annotations, which have no equivalent in the native CLI

0.6.0
-----

 * Support symfony/ai-mate 0.12

0.5.0
-----

 * Introduce Rector extension with inspect, preview, and apply tools
