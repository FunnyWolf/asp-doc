# Threat Intelligence

Threat Intelligence settings are used to configure ASP's IOC query capabilities. The current settings page has built-in AlienVault OTX support.

## Entry

Threat Intelligence settings are located in the `Threat Intelligence` Tab of System Settings.

![Threat Intelligence Settings](img.png)

## AlienVault OTX

After registering AlienVault OTX, you can get the API Key from the account settings page.

![Get OTX API Key](img_1.png)

## Configuration Items

| Field | Description |
|-------|-------------|
| Enabled | Whether to enable AlienVault OTX. |
| API Key | AlienVault OTX API Key. |
| Base URL | OTX API address, default `https://otx.alienvault.com/api/v1`. |
| Proxy | Optional proxy. |
| Timeout Seconds | Query timeout time. |

Proxy supports addresses starting with `http://`, `https://`, `socks4://`, or `socks5://`.

## Test and Audit

Before saving, you can use Test to verify configuration. The test uses the current configuration to access OTX's IPv4 general interface and confirm that API Key, Base URL, Proxy, and Timeout are available.

Saving configuration, testing connection, and revealing API Key are all written to Audit Log. API Key is hidden by default; audit records only record whether a value changed or was revealed, not plaintext secrets.

After saving configuration, the backend refreshes the OTX runtime cache so later queries use the latest configuration.

## Enrichment Flow

`Threat Intelligence Enrichment` Playbook will collect Artifacts from Case-associated Alerts, query threat intelligence for each unique Artifact, and write results to Artifact's Enrichment.

![Artifact Threat Intelligence Enrichment](img_2.png)

The written Enrichment type is `Threat Intelligence` and includes context such as Provider, risk level, reputation score, malicious judgment, tags, attack techniques, malware families, pulse summary, and raw data summary.

## Provider Behavior

The current settings page only configures AlienVault OTX. At runtime, if OTX is enabled and an API Key exists, the `AlienVaultOTX` Provider is used; otherwise it falls back to `MockTIProvider` for demos or testing.

Current OTX queries mainly handle IPv4, URL, MD5/SHA1/SHA256 file hashes. Unsupported Artifact types will be recorded as unsupported and will not write valid enrichment results.

## Usage Recommendations

- First use test function to confirm API Key and network are available.
- Configure Proxy for proxy environments.
- Control Timeout to avoid external services affecting investigation flow.
- Only enable OTX after confirming API Key is available.
- After executing Threat Intelligence Enrichment from Case, return to Artifact Enrichments to view results.

## Next Steps

- [Enrichment](../../workspace/enrichment/) — See how threat intelligence results are attached to Artifacts.
- [Playbook](../../workspace/playbook/) — Run `Threat Intelligence Enrichment` automation tasks.
- [Threat Intelligence Skill](../../integrations/skills/asp-threat-intelligence/) — Let Harness Agents query threat intelligence.
