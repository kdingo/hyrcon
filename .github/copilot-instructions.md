# Copilot instructions — HyRCON

Purpose: quick, actionable guidance for Copilot sessions working on this repository.

## Quick commands
- Build (Windows): gradlew.bat build
- Build (Unix): ./gradlew build
- Run all tests: ./gradlew test
- Run a single test (pattern): ./gradlew test --tests "com.example.MyTestClass.myTestMethod"  
  Use package-qualified class and optional method (supports wildcards).
- Run checks (if configured): ./gradlew check
- Java toolchain: configured for Java 25 in build.gradle.kts (use Gradle toolchains).

## High-level architecture
- This is a Hytale Java plugin packaged with the `hytale-mod` Gradle plugin. The plugin entrypoint is HyRCON (extends JavaPlugin).
- Lifecycle: HyRCON.start() loads HyRconConfiguration, instantiates HyRconServer, installs a CommandExecutor delegate, and starts the server. shutdown() unregisters hooks and stops the server.
- Configuration: HyRconConfiguration reads from environment variables and from a config.yml placed in the plugin data directory. A generated config.yml.example is created at runtime if missing. When present, file overrides are merged into the environment (file values win).
- Protocols: HyRconProtocol enum selects behaviour: HYRCON (legacy line-based) or SOURCE_RCON (Source-compatible RCON). Default port and behaviours are declared in the enum.
- Command execution: CommandExecutor is a small interface with implementations in PlaceholderCommandExecutor and DispatcherCommandExecutor. DispatcherCommandExecutor submits to the server's CommandManager, collects output, and enforces a timeout.
- Packaging: processResources expands manifest.json placeholders (plugin metadata) based on Gradle project properties.

## Key conventions and repository specifics
- Configuration sources and precedence:
  - Environment variables: HYRCON_* prefer these names; legacy RCON_* variables are also accepted.
  - config.yml in the plugin data directory can override environment variables (file wins).
  - Supported keys in config.yml: enabled, bind/host, port, protocol, password.
  - The config parser supports quoting and inline comments, and treats `~`/`null`/empty as unset.
- Protocol selection token: use `source` for Source RCON compatibility, `hyrcon` for legacy mode.
- Default ports: SOURCE_RCON default 25575; HYRCON default 5522.
- Manifest and build: manifest.json under resources uses Gradle expansion properties (plugin_main_entrypoint, plugin_author, etc.). Keep those properties in Gradle properties when changing packaging.
- Java version: the project uses Gradle toolchain for Java 25; do not run with a lower Java version unless adjusted in build files.

## Important files to reference (not exhaustive)
- src/main/java/to/dstn/hytale/hyrcon/HyRCON.java
- src/main/java/to/dstn/hytale/hyrcon/HyRconServer.java
- src/main/java/to/dstn/hytale/hyrcon/HyRconConfiguration.java
- src/main/java/to/dstn/hytale/hyrcon/HyRconProtocol.java
- src/main/resources/manifest.json (template expanded at build time)

## Notes for Copilot sessions
- Prefer reading lifecycle and configuration code first (HyRCON, HyRconConfiguration, ConfigFile helpers) to understand runtime behaviour and defaults.
- When suggesting changes to config behaviour or defaults, update both the code (HyRconConfiguration/ConfigFile) and the example/template in resources.
- Tests and static checks, if added, will be run via Gradle wrappers. Use the wrapper (gradlew/gradlew.bat) to ensure consistent toolchain.

(If this file already existed, it was expanded/updated to include build commands, architecture, and repo-specific conventions.)
