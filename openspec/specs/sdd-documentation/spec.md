# sdd-documentation Specification

## Purpose

Give readers one place to learn about spec-driven development and find the repository's OpenSpec guides.

## Requirements

### Requirement: Discoverable SDD section

The site MUST expose a Spec-Driven Development section under AI & Tools. The AI index MUST link to the same section index.

#### Scenario: Finding SDD documentation

- **WHEN** a reader opens Spec-Driven Development from AI & Tools or follows the SDD link from the AI index
- **THEN** both entry points lead to the section index

### Requirement: SDD section index

The section index MUST list the general SDD explanation first, followed by the OpenSpec concepts, workflow how-to, and command reference. Each entry MUST link to its page and show its title and abstract.

#### Scenario: Finding a guide from the section index

- **WHEN** a reader follows any of the four entries
- **THEN** the link opens the corresponding page at its canonical location in the SDD section
