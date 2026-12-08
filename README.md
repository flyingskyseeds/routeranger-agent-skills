# Routeranger agent skill

Use an agent with Routeranger's public API for workflows you choose. Examples
include bringing Clients, Products, Vehicles and Depots from existing systems into Routeranger, generating
Invoices with external payments and adjustments, Stops and waiting Routes, and obtaining tracking or Invoice links.
Agents can also download Invoice PDFs and use your authorized systems to archive
documents or send links/files to clients and drivers. These are examples, not a
required sequence or a restriction on other workflows supported by the API.

Install the complete [routeranger-operations](skills/routeranger-operations/SKILL.md)
folder using your agent host's skill installation process. The host needs HTTPS
request tools and secure credential storage, plus access to other systems when your
task requires it. The skill
supplies instructions; it does not install a connector or run a background sync.

An active Founder or Manager creates their own associate-owned API key in
**Preferences → API Access**. Store it in your agent host's secret store; never paste
it into a conversation or commit it to a repository. Permissions remain controlled
by Routeranger. Available actions follow the current API guide/OpenAPI and the
key’s `me.php` capabilities.

- Public API: https://routeranger.com/api/v1/client
- [API guide](https://routeranger.com/api/v1/client/guide.php)
- [OpenAPI contract](https://routeranger.com/api/v1/client/openapi.php)

Version 1.5.0 (API 1.10). This package contains only instructions, agent metadata and the
[Apache 2.0 license](LICENSE). The license covers these materials, not the hosted
service, source systems or customer data.
