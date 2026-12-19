## Intro

## Content Guidelines

> [!WARNING]
> This project follows structured content guidelines to maintain consistency and quality across all documentation.
> Content guidelines are described in the `CONTENT.md` file at the repository root.

## Nicola's Routines (daily, weekly, monthly and yearly) ⭐⭐⭐

- [Nicola's Routines](nicola-routines/nicola-routines.md): Reference document listing all routines organized by persona, frequency, and entry point, with complete metadata including priority, estimated time, dependencies, and outcomes. - Reference: All routines
- [Nicola's Routines - Explanation](nicola-routines/nicola-routines-explanation.md): Explanation of the rationale behind personal routines, workflow patterns, and the strategic thinking behind daily, weekly, monthly, and yearly habits. - Explanation: Routine rationale
- [Nicola's Routines System Architecture](nicola-routines/nicola-routines-architecture.md): Architectural design document explaining the persona/agent model, entry point system, and overall architecture of Nicola's routines system for managing different life roles. - Explanation: System architecture
- [Nicola's Routines Core Principles](nicola-routines/nicola-routines-principles.md): Core principles that guide routine definition and execution, ensuring consistency, effectiveness, and alignment with personal and professional goals. - Explanation: Core principles
- [Nicola's Routines Personas Reference](nicola-routines/nicola-routines-personas.md): Reference document defining all personas in Nicola's routines system, including activation triggers, context boundaries, routines, and entry points for each persona. - Reference: Persona definitions
- [Nicola's Routines Entry Points Catalog](nicola-routines/nicola-routines-entry-points.md): Reference catalog of all entry points in Nicola's routines system, organized by type, with trigger conditions, associated personas, and triggered routines. - Reference: Entry point catalog
- [How to Define a Routine](nicola-routines/nicola-routines-howto-define-routine.md): Step-by-step guide for defining new routines in Nicola's routines system, including persona assignment, entry point configuration, and metadata requirements. - Howto: Define routines
- [How to Activate a Persona](nicola-routines/nicola-routines-howto-activate-persona.md): Step-by-step guide for activating personas in Nicola's routines system, including automatic and manual activation, context switching, and multi-persona handling. - Howto: Activate personas
- [How to Configure Entry Points](nicola-routines/nicola-routines-howto-configure-entry-point.md): Step-by-step guide for configuring entry points in Nicola's routines system, including notification system setup, trigger configuration, and integration with external systems. - Howto: Configure entry points
- [How to Review and Update Routines](nicola-routines/nicola-routines-howto-review-routines.md): Step-by-step guide for reviewing and updating routines in Nicola's routines system, including effectiveness evaluation, usage analysis, and change management. - Howto: Review routines

## Nicola's Day by Day Usage ⭐⭐⭐

[Personal NixOS Config](https://github.com/breezeight/breezeight-nix-darwin-config/blob/main/README.md):

- `cd ~/breezeight-nix-darwin-config && sudo darwin-rebuild switch --flake .`

[Tmux](dev/tmux.md)

[Task Management](https://docs.google.com/document/d/1pqpudk1zsh2APZGZ1RjIKj6W_vMg4-Tz-MH9IX70F4g/edit?tab=t.0#heading=h.2et92p0):
- OpenProject
- Calendar
- Cal 
- Doodle

Personal Routines:
- [Nicola's Routines](nicola-routines/nicola-routines.md): Reference document listing all routines organized by persona, frequency, and entry point, with complete metadata including priority, estimated time, dependencies, and outcomes. - Reference: All routines
- [Nicola's Routines - Explanation](nicola-routines/nicola-routines-explanation.md): Explanation of the rationale behind personal routines, workflow patterns, and the strategic thinking behind daily, weekly, monthly, and yearly habits. - Explanation: Routine rationale
- [Nicola's Routines System Architecture](nicola-routines/nicola-routines-architecture.md): Architectural design document explaining the persona/agent model, entry point system, and overall architecture of Nicola's routines system for managing different life roles. - Explanation: System architecture
- [Nicola's Routines Core Principles](nicola-routines/nicola-routines-principles.md): Core principles that guide routine definition and execution, ensuring consistency, effectiveness, and alignment with personal and professional goals. - Explanation: Core principles
- [Nicola's Routines Personas Reference](nicola-routines/nicola-routines-personas.md): Reference document defining all personas in Nicola's routines system, including activation triggers, context boundaries, routines, and entry points for each persona. - Reference: Persona definitions
- [Nicola's Routines Entry Points Catalog](nicola-routines/nicola-routines-entry-points.md): Reference catalog of all entry points in Nicola's routines system, organized by type, with trigger conditions, associated personas, and triggered routines. - Reference: Entry point catalog
- [How to Define a Routine](nicola-routines/nicola-routines-howto-define-routine.md): Step-by-step guide for defining new routines in Nicola's routines system, including persona assignment, entry point configuration, and metadata requirements. - Howto: Define routines
- [How to Activate a Persona](nicola-routines/nicola-routines-howto-activate-persona.md): Step-by-step guide for activating personas in Nicola's routines system, including automatic and manual activation, context switching, and multi-persona handling. - Howto: Activate personas
- [How to Configure Entry Points](nicola-routines/nicola-routines-howto-configure-entry-point.md): Step-by-step guide for configuring entry points in Nicola's routines system, including notification system setup, trigger configuration, and integration with external systems. - Howto: Configure entry points
- [How to Review and Update Routines](nicola-routines/nicola-routines-howto-review-routines.md): Step-by-step guide for reviewing and updating routines in Nicola's routines system, including effectiveness evaluation, usage analysis, and change management. - Howto: Review routines


## Yoga

## Development Best Practices

Very important ⭐⭐⭐:

- [DevOps And DevSecOps Culture Explanation](dev/development_best_practices/devops_and_devsecops_culture_explanation.md)

## Testing

- [Automation Testing with Joe Colantonio](https://www.youtube.com/@JoeColantonio/search?query=contract%20testing) - The #1 place for Automation Testing Tutorials, News, & Tips!

- [Contract Testing](dev/contract_testing.md) - General guide about contract testing

- [Elixir Testing](dev/elixir/elixir.md) - Testing with ExUnit, doctests, and property-based testing

- [JavaScript Testing](dev/javascript/javascript_testing.md) - Testing with Jest and other JavaScript testing tools

- [AWS Testing](dev/aws.md#testing-aws-services) - Testing AWS services with ElasticMQ and LocalStack

## Authentication and Authorization

Services:

- [Keycloak](dev/authetication_and_authorization/keycloak-explanation.md)
- [OAuth2 Proxy](dev/authetication_and_authorization/oauth2-proxy.md)

Protocols:

- [OAuth 2 Explanation](dev/authetication_and_authorization/oauth2-explanation.md)
- [OIDC Explanation](dev/authetication_and_authorization/oidc-protocol-explanation.md)

## DevOps

### GitOps

- [Salt Project](dev/salt_project.md)

> **⚠️ Important Notice:** Salt is now owned by VMware; consider other tools(Ansible, ....) for better community support.

### AWS

[AWS](dev/aws.md)

#### HOWTOS

Credentials:

- [AWS IAM Credentials 1Password](dev/aws/aws-howto-iam-credentials-1password.md): How to Use 1Password to Securely Store Your AWS credentials

S3:

- [AWS S3](dev/aws/aws-howto-s3-download-upload-files.md)

### Virtualization and Containers

[Docker](dev/docker.md)

[Docker Compose](dev/docker-compose.md)

[Docker and Docker Compose arguments and environment variables management in complex projects](dev/docker-and-docker-compose-arg-env-management-in-complex-project.md)

### Nix

Breezeight NixOS Config on OSX:

- [**Breezeight Nix Config**](dev/nix/nix-breezeight-config-osx-and-linux-overview.md)
- [Nix Darwin Overview](dev/nix/nix-darwin-overview.md)

Home Manager Day by Day Usage:

- [Home Manager Configuration Overview and Options](dev/nix/nix-homemanager-configuration-overview-and-options.md)
- [Home Manager Nix Darwin Module Docs](dev/nix/nix-homemanager-nix-darwin-module-docs.md): links to the official docs + some notes.

All the other Nix related docs are indexed in the [Nix Index](dev/nix/nix-index.md) folder.

## Programming Languages ⭐⭐⭐

This section provides comprehensive documentation about programming languages, structured using the Diátaxis framework for optimal learning and reference.

### Cross-Language Comparison
[Programming Languages Concept Comparison](dev/cross-languages-concept-comparison.md): Side-by-side comparison of key programming concepts across Python, TypeScript, Go, Ruby, and Elixir to help experienced developers understand differences and similarities.

### Documentation Structure
Our language documentation follows the Diátaxis framework with:
- **Reference documents** (`*-index.md`): Comprehensive language facts and features
- **Explanation documents** (`*-explanation.md`): Comparative analysis and conceptual understanding
- **Cross-language comparison**: Side-by-side concept comparisons

**Related Rules:**
- [Language Documentation Structure Rules](https://github.com/breezeight/nik-kh/blob/develop/guidelines/content/language-structure.md) - 18-section standardized structure for language indexes
- [Cross-Language Comparison Rules](https://github.com/breezeight/nik-kh/blob/develop/guidelines/content/cross-language.md) - Requirements for comparison tables and consistency
- [Diátaxis Framework Rules](https://github.com/breezeight/nik-kh/blob/develop/guidelines/content/diataxis.md) - Document type classification and naming conventions

### JavaScript and TypeScript

- [JavaScript and TypeScript Index](dev/javascript/javascript-typescript-index.md): Comprehensive index of JavaScript and TypeScript resources, covering core concepts, advanced topics, testing, and practical guides for modern web development.
- [TypeScript Reference](dev/javascript/typescript-index.md): Comprehensive reference covering TypeScript's type system, async model, error handling, and core programming concepts for experienced developers.
- learning paths: [JavaScript and TypeScript Learning Paths](dev/javascript/javascript-typescript-learningpaths.md)

### Go Lang

[Go Reference](dev/go/go-index.md): Comprehensive reference covering Go's type system, concurrency model, error handling, and core programming concepts for experienced developers.

### Python

[NICOLA's LEGACY GOOGLE docs](https://drive.google.com/drive/u/1/folders/1E5SPSk__OBUlzkI0crqYYpp00ZtX702W):

- [[GUIDE] Python Libraries for AI and Data Science](https://drive.google.com/open?id=1g21eheWYwJ5cmx7aBnUP1tb8273QiWuau8l5B4Mcm5A&usp=drive_copy)
- [[GUIDE] Python Optimization and Profilers](https://drive.google.com/open?id=1vYvuQ0ysCib_QUqEnqSNxvc8jwOMKseMQFsbRua3rQQ&usp=drive_copy)
- [Python Ecosystem Addictive Best Practices.md](https://drive.google.com/open?id=10hcTGoiNRBIGbrFAThwi2SP2LCexFjlr&usp=drive_copy)
- [[GUIDE] Django](https://drive.google.com/open?id=1lKWZD3xmjfkkxQRjPl1jw_D4cWT65T9jEtE-alYozHo&usp=drive_copy)
- [[GUIDE] Python - DevOps](https://drive.google.com/open?id=1ieHAj7gzka9vSHhiSwOkyuyq_4UpAheN9QjJKQTiQ_8&usp=drive_copy)
- [[GUIDE] FastAPI: rest and grapql](https://drive.google.com/open?id=1d3F_p_xT-88ybr0DuZfgM6QwyezfcSK3F1F-90wOH7o&usp=drive_copy)
- [[GUIDE] Python Learning Path](https://drive.google.com/open?id=1EHLEXq6bvdgOrvUPGygXsUeAf4azMKYuHaaZWxbDeNw&usp=drive_copy)
- [Django Learning Materials](https://drive.google.com/open?id=1aAuy55LzI5xI1RF8Fv67TBJOc1ArRFGm&usp=drive_copy)

#### Learning Python Language and Standard Library

[🌟 SEE NICOLA'S NOTES about python language and standard library 🌟](dev/python-language-reference-nicola/python-learning.md)

- This is my personal notes about python language and standard library. The one that I use to learn python and to understand the big picture.

These links are tentative of make AI summarize the python language reference. THE PROBLEM is that the original text is meant to be read by developers of the core of language, so it **is too technical**:

- [python-official-language-reference-with-ai](dev/python-official-language-reference-with-ai.md): this is tentative of make AI summarize the python language reference. THE PROBLEM is that the original text is meant to be read by developers of the core of language, so it **is too technical**.

#### Pythons Devops - Packaging - Dependencies management

- [Python Devops](https://docs.google.com/document/d/1ieHAj7gzka9vSHhiSwOkyuyq_4UpAheN9QjJKQTiQ_8/edit?tab=t.0#heading=h.v1qbc2g302w8)

General explanation:

- [Python Packaging Explanation](dev/python-language-reference-nicola/python-packaging-explanation.md)

Specific tools:

- [uv explanation](dev/python-language-reference-nicola/uv-explanation.md)

#### Python Webserver

- [Python Webserver Explanation](dev/python-language-reference-nicola/python-webserver-explanation.md)

#### Django

- [Django](dev/django/django-settings-best-practices-explanation.md)
- [Django Celery](dev/python-language-reference-nicola/celery-explanation.md)

#### Distributed Systems

- [Django Celery](dev/python-language-reference-nicola/celery-explanation.md)

#### Python Type Hints

- [Python Type Hints Explanation](dev/python-language-reference-nicola/stdlib-devtools-typing-explanation.md): this is a high level explanation of type hints, a good starting point to understand the big picture.
- [Python Type Hints HOWTO](dev/python-language-reference-nicola/stdlib-devtools-typing-howto.md): how to use type hints in practice.
- [Python Type Hints Reference](dev/python-language-reference-nicola/stdlib-devtools-typing-reference.md): reference of all type hints.
- [Python Type Hints Tutorial](dev/python-language-reference-nicola/stdlib-devtools-typing-tutorial.md): tutorial to learn type hints.

## Security and cryptography

Explanations:

- [Cryptography, passwords, hashing, salting, encryption](dev/cryptography-passwords-hashing-salting-encryption.md)

- [PGP GPG](dev/cryptography-pgp-gpg.md)

- [SSH](dev/cryptography-ssh.md):

  - Main Topics: SSH Protocol and SSH Keys concepts, Public-key cryptography explanation, SSH host keys, Best practices for SSH keys, SSH Agent overview and usage
  - HOWTOs **SSH Keys**: How to get SSH Key Fingerprint, How to use a specific private key to SSH into a remote server, How to generate Ed25519 Key, How to organize SSH keys and config in subfolder `~/.ssh/my_project`
  - HOWTOs **SSH Agent**: How to configure the ssh-agent, How to add a key to your ssh-agent, How to use SSH Agent with AWS SSM (marked as TODO)
  - **Security Best Practices**: How to keep private keys private, How to use 1Password to protect private keys, How to use passphrases and add keys to ssh-agent, How to keep track of actively used SSH keys, How to rotate SSH keys
  - Additional Topics: SSH host key verification, SSH Agent Forwarding, Git SSH configuration, Specific SSH Agents (1Password Agent), SSH agent on OSX, Tailscale SSH key generation (marked as WIP)

- [SSH Tunneling - SSH port forwarding](dev/cryptography-ssh-tunneling-ssh-port-forwarding.md)

VPN:

- [Tailscale](dev/tailscale_index.md)

## Most important HOWTOs

- [SSH](dev/cryptography-ssh-basic-howto.md)
  - create and use SSH keys with 1Password or other tools