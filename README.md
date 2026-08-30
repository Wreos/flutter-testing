# flutter-cursor-plugin

> [!IMPORTANT]
> **This project was archived on August 30, 2026 and is no longer maintained.**
> Do not use this repository as the source of current Flutter or Dart AI-agent
> guidance. Use the official Flutter and Dart tooling linked below.

This repository is preserved as a read-only historical reference. It previously
provided Cursor-specific agents, commands, rules, and skills for Flutter
development and testing.

## Recommended official setup

Flutter now maintains an official agent-plugin ecosystem with Flutter skills,
Dart skills, rules, and the Dart and Flutter MCP server. It supports Cursor and
other compatible coding agents.

- [Get started developing with AI](https://docs.flutter.dev/ai/get-started) —
  current installation instructions for Cursor and other agents.
- [Official Flutter Agent Plugins](https://github.com/flutter/agent-plugins) —
  Flutter-maintained skills, rules, and plugin configuration.
- [Official Dart skills](https://github.com/dart-lang/skills) — Dart-maintained
  agent skills.
- [Dart and Flutter MCP server](https://docs.flutter.dev/ai/mcp-server) — live
  analyzer, test, runtime, and project tooling for AI agents.

Follow the official setup guide rather than copying configuration or commands
from this archived repository. The official documentation is the maintained
source of truth.

## Migrating from this plugin

1. Disable or remove `flutter-cursor-plugin` from Cursor.
2. Follow the Cursor instructions in the official
   [Flutter AI setup guide](https://docs.flutter.dev/ai/get-started).
3. Install the official Flutter and Dart skills and configure the Dart and
   Flutter MCP server as described there.
4. Review any rules, commands, or skills copied from this repository and remove
   them if they duplicate or conflict with the official tooling.
5. Keep only project-specific policies that your team still needs, then verify
   them against the current Flutter and Dart documentation.

## Historical contents

The archived source remains available for reference, including its former
Flutter testing, release-readiness, CI, security-review, Figma, and Patrol
workflows. These assets receive no compatibility, security, or documentation
updates and should not be treated as current recommendations.

No new features, fixes, releases, issues, or pull requests are planned.

## License

The historical source remains available under the [MIT License](LICENSE).
