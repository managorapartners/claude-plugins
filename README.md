# Managora plugins for Claude

Plugins from Managora, a Spanish law firm and gestoría. Each one bundles a skill with Managora's read-only connector (https://managora.net/mcp/claude), which searches a catalog of more than 500 Spanish administrative and legal procedures.

- `managora-spain-inheritance-tax`: inheritance and gift tax, plusvalía, accepting and dividing an inheritance.
- `managora-spain-non-residents`: taxes and property in Spain for people who live abroad, and moving to or from Spain.

More about the connector: https://managora.net/en/apps-ia

## Install in Claude Code

```bash
claude plugin marketplace add managorapartners/claude-plugins
claude plugin install managora-spain-inheritance-tax@managora
claude plugin install managora-spain-non-residents@managora
```

In the Claude apps, install them from the plugin directory.
