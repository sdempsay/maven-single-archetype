# ${groupId}.${artifactId} Instrcuations
This is a single module Java project built with maven

## Rules
- **See:** `/config/.config/opencode/AGENTS.md` for core rules.
- If you feel yourself getting stuck (seeing looping input/output) stop and ask the user to make a choice to get yourself un-stuck
- When adding/updating dependencies in pom.xml, search for known CVEs using `websearch` before committing

## Build & Test
```bash
mvn test                   # Run all tests
mvn checkstyle:check       # Runs checkstyle
mvn checkstyle:checkstyle  # Builds usable checkstyle report in target/reports/checkstyle-*.html
mvn verify                 # Build + test + package
mvn clean install          # Clean build
```
