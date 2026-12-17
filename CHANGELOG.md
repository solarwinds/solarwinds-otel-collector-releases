# Changelog

## vNext
- Updates the [NVIDIA GPU (DCGM) integration example](./examples/integrations/nvidia_dcgm/config.yaml) to support the field and label names that NVIDIA DCGM Exporter `4.9.0` and `4.10.0` use by default (for example `DCGM_FI_DEV_GPU_UTIL_RATIO`, `DCGM_FI_DEV_FB_USED_BYTES`, `DCGM_FI_DEV_SM_CLOCK_HERTZ`, `DCGM_FI_PROF_PCIE_TX_BYTES_PER_SECOND`, `DCGM_FI_SYSTEM_DRIVER_VERSION`). They are converted to the same `nvidia.gpu.*` metrics, units and attributes as the legacy names.

## v0.165.3
- Consumes public solarwinds-otel-collector-contrib v0.165.3 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01653)
- Consumes private solarwinds-otel-collector-contrib v0.165.3 changes:
  - No changes

## v0.165.2
- Consumes public solarwinds-otel-collector-contrib v0.165.2 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01652)
- Consumes private solarwinds-otel-collector-contrib v0.165.2 changes:
  - No changes

## v0.165.1
- Consumes public solarwinds-otel-collector-contrib v0.165.1 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01651)
- Consumes private solarwinds-otel-collector-contrib v0.165.1 changes:
  - Adds firewall support for Cisco ASA, Palo Alto, Fortigate and Firepower to `jobengineextension` and `jobengineprocessor`:
  discovery and polling of tunnels, remote access sessions and connection statistics with traffic rates in bits per second,
  and assignment of an encrypted Palo Alto or Cisco ASA CLI credential through `AssignPollingCredentialActionRequest`.

## v0.165.0
- Consumes public solarwinds-otel-collector-contrib v0.165.0 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01650)
- Consumes private solarwinds-otel-collector-contrib v0.165.0 changes:
  - Updates OpenTelemetry modules to [v1.71.0/v0.165.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.165.0)
  - Updates golang to 1.27.4
- Updates OpenTelemetry modules to [v1.71.0/v0.165.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.165.0)
- Removes `wavefrontreceiver` and `signalfxreceiver` from the `playground` distribution; both were removed upstream ([#51397](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51397), [#51934](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51934)).
- Adds new upstream components to the `playground` distribution: `natsexporter`, `filetelemetrypolicyextension`, `redisfleettrackerextension`, `partitioningprocessor`, `telemetrypolicyprocessor`, `verifyprocessor`, `gnmireceiver` and `natsreceiver`.

## v0.161.7
- Consumes public solarwinds-otel-collector-contrib v0.161.7 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01617)
- Consumes private solarwinds-otel-collector-contrib v0.161.7 changes:
  - No changes

## v0.161.6
- Consumes public solarwinds-otel-collector-contrib v0.161.6 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01616)
- Consumes private solarwinds-otel-collector-contrib v0.161.6 changes:
  - No changes

## v0.161.5
- Consumes public solarwinds-otel-collector-contrib v0.161.5 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01615)
- Consumes private solarwinds-otel-collector-contrib v0.161.5 changes:
  - Updates golang to 1.27.3

## v0.161.4
- Consumes public solarwinds-otel-collector-contrib v0.161.4 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01614)
- Consumes private solarwinds-otel-collector-contrib v0.161.4 changes:
  - No changes
- Adds an [NVIDIA GPU (DCGM) integration example](./examples/integrations/nvidia_dcgm/config.yaml) compatible with SolarWinds Observability SaaS. It scrapes the NVIDIA DCGM Exporter Prometheus endpoint and converts `DCGM_FI_*` metrics to `nvidia.gpu.*` metrics with OpenTelemetry-style names, units and attributes.

## v0.161.3
- Consumes public solarwinds-otel-collector-contrib v0.161.3 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01613)
- Consumes private solarwinds-otel-collector-contrib v0.161.3 changes:
  - Updates golang to 1.26.9

## v0.161.1
- Consumes public solarwinds-otel-collector-contrib v0.161.1 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01611)
- Consumes private solarwinds-otel-collector-contrib v0.161.1 changes:
  - No changes

## v0.161.0
- Consumes public solarwinds-otel-collector-contrib v0.161.0 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01610)
- Consumes private solarwinds-otel-collector-contrib v0.161.0 changes:
  - Updates OpenTelemetry modules to [v1.67.0/v0.161.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.161.0)
- Adds a [DNS Query integration example](./examples/integrations/dnsquery/config.yaml) compatible with SolarWinds Observability SaaS.
- Updates [host integration example](./examples/integrations/host/config.yaml) to explicitly configure `attributes: [cpu, state]` for `system.cpu.time` and `system.cpu.utilization` metrics, required since v0.157.0 where the `cpu` attribute became opt-in.
- Renames the `deltatorate` processor to `delta_to_rate` in the Apache, Elasticsearch, Host, IIS, Memcached, Nginx and Zookeeper integration examples — the old name became a deprecated alias upstream in v0.158.0 and logs a deprecation warning on startup, so these examples now require collector v0.158.0 or newer
- Adds `sw.host.last_boot` resource attribute to [host integration example](./examples/integrations/host/config.yaml) via `transform/lastboot` processor; promotes `osdetails.boottime` from `swo.hostinfo.uptime` datapoint to resource attribute in 100-ns Unix ticks format, aligned with `nc.lastBoot` for reboot alert parity
- Updates OpenTelemetry modules to [v1.67.0/v0.161.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.161.0)
- Pins [processor/k8sattributesprocessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.161.0/processor/k8sattributesprocessor) to v1.0.0 in the `verified`, `playground` and `k8s` distributions — its signals were promoted to stable upstream in v0.161.0, which moves the module off the shared version line
- Drops the `replaces:` entries that pinned every SolarWinds contrib component (public and private) to `v0.157.7-0.2026091710...` pseudo-versions in all four distributions. Those pins were release-prep scaffolding from a point where the contrib repos had not tagged `v0.161.0` yet; with the tags published, the components now resolve to `v0.161.0` as the manifests declare. Previously the collector reported version `0.157.6` at runtime despite being built as `0.161.0`.
- Adds the following upstream components to the `playground` distribution, which carries the full upstream component set:
  - [extension/dbauth/awsiamdbauthextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.161.0/extension/dbauth/awsiamdbauthextension) (first published upstream in v0.158.0)
  - [extension/sdnotifyextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.161.0/extension/sdnotifyextension) (first published upstream in v0.159.0)
  - [processor/rollingspanlatencyprocessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.161.0/processor/rollingspanlatencyprocessor) (new upstream in v0.161.0)
  - [processor/signingprocessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.161.0/processor/signingprocessor) (first published upstream in v0.160.0)
  - [receiver/dnscheckreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.161.0/receiver/dnscheckreceiver) (first published upstream in v0.158.0)

## v0.157.3
- Updates golang to 1.26.6
- Consumes public solarwinds-otel-collector-contrib v0.157.3 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01573)
- Consumes private solarwinds-otel-collector-contrib v0.157.3 changes:
  - No changes

## v0.157.0
- Consumes public solarwinds-otel-collector-contrib v0.157.0 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01570)
- Consumes private solarwinds-otel-collector-contrib v0.157.0 changes:
  - Updates OpenTelemetry modules to [v1.63.0/v0.157.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.157.0)
- Updates OpenTelemetry modules to [v1.63.0/v0.157.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.157.0)

## v0.152.6
- Consumes public solarwinds-otel-collector-contrib v0.152.6 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01526)
- Consumes private solarwinds-otel-collector-contrib v0.152.6 changes:
  - No changes
- Adds receiver to `k8s` distribution: [kubeletstatsreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/kubeletstatsreceiver)
- Adds receiver to `verified` distribution: [windowseventlogreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/windowseventlogreceiver)

## v0.152.4
- Consumes public solarwinds-otel-collector-contrib v0.152.4 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01524)
- Consumes private solarwinds-otel-collector-contrib v0.152.4 changes:
  - No changes
- Changed the `k8s` distribution Docker image to use the distroless (`gcr.io/distroless/cc-debian12`) base image; all other distributions continue to use Debian slim.

## v0.152.2
- Adds receiver to `verified` and `playground` distributions: [osconfigreceiver](https://github.com/solarwinds-cloud/solarwinds-otel-collector-contrib/tree/main/receiver/osconfigreceiver)
- Consumes public solarwinds-otel-collector-contrib v0.152.2 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01522)
- Consumes private solarwinds-otel-collector-contrib v0.152.2 changes:
  - Added `osconfigreceiver` receiver

## v0.152.1
- Consumes public solarwinds-otel-collector-contrib v0.152.1 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01521)
- Consumes private solarwinds-otel-collector-contrib v0.152.1 changes:
  - No changes

## v0.152.0
- Consumes public solarwinds-otel-collector-contrib v0.152.0 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01520)
- Consumes private solarwinds-otel-collector-contrib v0.152.0 changes:
  - Updates OpenTelemetry modules to [v1.58.0/v0.152.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.152.0)
- Updates OpenTelemetry modules to [v1.58.0/v0.152.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.152.0)
- :warning: Removes `dnslookupprocessor` from the `playground` distribution — deleted from upstream [opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib) as of v0.151.0

## v0.150.3
- Consumes public solarwinds-otel-collector-contrib v0.150.3 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01503)
- Consumes private solarwinds-otel-collector-contrib v0.150.3 changes:
  - No changes

## v0.150.2
- Consumes public solarwinds-otel-collector-contrib v0.150.2 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01502)
- Consumes private solarwinds-otel-collector-contrib v0.150.2 changes:
  - No changes
- Added `pprofextension` to the `verified` distribution for diagnostics support

## v0.150.0
- Consumes public solarwinds-otel-collector-contrib v0.150.0 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01500)
- Consumes private solarwinds-otel-collector-contrib v0.150.0 changes:
  - Updates OpenTelemetry modules to [v1.56.0/v0.150.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.150.0)
- Updates OpenTelemetry modules to [v1.56.0/v0.150.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.150.0)

## v0.145.10
- Consumes public solarwinds-otel-collector-contrib v0.145.10 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v014510)
- Consumes private solarwinds-otel-collector-contrib v0.145.10 changes:
  - No changes
- Updates golang to 1.25.9

## v0.145.8
- Consumes public solarwinds-otel-collector-contrib v0.145.8 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01458)
- Consumes private solarwinds-otel-collector-contrib v0.145.8 changes:
  - No changes

## v0.145.6
- Consumes public solarwinds-otel-collector-contrib v0.145.6 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01456)
- Consumes private solarwinds-otel-collector-contrib v0.145.6 changes:
  - No changes

## v0.145.5
- Consumes public solarwinds-otel-collector-contrib v0.145.5 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01455)
- Consumes private solarwinds-otel-collector-contrib v0.145.5 changes:
  - No changes

## v0.145.4
- Consumes public solarwinds-otel-collector-contrib v0.145.4 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01454)
- Consumes private solarwinds-otel-collector-contrib v0.145.4 changes:
  - No changes
- [Host integration example](./examples/integrations/host/config.yaml): Updates calculation of system.memory.utilization.aggregated metric to include only `used` state

## v0.145.3
- Consumes public solarwinds-otel-collector-contrib v0.145.3 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01453)
- Consumes private solarwinds-otel-collector-contrib v0.145.3 changes:
  - No changes

## v0.145.2
- Consumes public solarwinds-otel-collector-contrib v0.145.2 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01452)
- Consumes private solarwinds-otel-collector-contrib v0.145.2 changes:
  - No changes
- Adds exporter to verified distribution: [loadbalancingexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter/loadbalancingexporter)
- Adds processor to verified distribution: [tailsamplingprocessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor)

## v0.145.1
- Consumes public solarwinds-otel-collector-contrib v0.145.1 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01451)
- Consumes private solarwinds-otel-collector-contrib v0.145.1 changes:
  - Updates golang to 1.25.7
- Updates golang to 1.25.7

## v0.145.0
- Updates OpenTelemetry modules to [v1.51.0/v0.145.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.145.0)
- Consumes public solarwinds-otel-collector-contrib v0.145.0 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01450)
- Consumes private solarwinds-otel-collector-contrib v0.145.0 changes:
  - Updates golang to 1.25.6
  - Updates OpenTelemetry modules to [v1.51.0/v0.145.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.145.0)
- Adds processor to playground distribution: [lookupprocessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.145.0/processor/lookupprocessor)
- Adds receiver to playground distribution: [macosunifiedloggingreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.145.0/receiver/macosunifiedloggingreceiver)
- Adds connector to playground distribution: [metricsaslogsconnector](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.145.0/connector/metricsaslogsconnector)
- Adds extension to playground distribution: [azureencodingextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.145.0/extension/encoding/azureencodingextension)
- Removes deprecated `exporter/carbonexporter` from playground distribution
- Updates golang to 1.25.6

## v0.140.8
- Consumes public solarwinds-otel-collector-contrib v0.140.8 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01408)
- Consumes private solarwinds-otel-collector-contrib v0.140.8 changes:
  - No changes

## v0.140.7
- Consumes public solarwinds-otel-collector-contrib v0.140.7 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01407)
- Consumes private solarwinds-otel-collector-contrib v0.140.7 changes:
  - No changes

## v0.140.6
- Consumes public solarwinds-otel-collector-contrib v0.140.6 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01406)
- Consumes private solarwinds-otel-collector-contrib v0.140.6 changes:
  - No changes
- Added receivers to verified distribution: [mongodbreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/receiver/mongodbreceiver), [mysqlreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/receiver/mysqlreceiver), [postgresqlreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/receiver/postgresqlreceiver), [sqlserverreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/receiver/sqlserverreceiver)
- Fixed CVE-2025-68973 in Linux Docker images

## v0.140.5
- Consumes public solarwinds-otel-collector-contrib v0.140.5 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01405)
- Consumes private solarwinds-otel-collector-contrib v0.140.5 changes:
  - No changes

## v0.140.4
- Consumes public solarwinds-otel-collector-contrib v0.140.4 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01404)
- Consumes private solarwinds-otel-collector-contrib v0.140.4 changes:
  - No changes

## v0.140.3
- Consumes public solarwinds-otel-collector-contrib v0.140.3 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01403)
- Consumes private solarwinds-otel-collector-contrib v0.140.3 changes:
  - No changes
- Removed PAM packages from Linux Docker images to address CVE-2025-6020 and CVE-2024-22365
- Bumped debian:bookworm-slim base image to latest version

## v0.140.2
- Consumes public solarwinds-otel-collector-contrib v0.140.2 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01402)
- Consumes private solarwinds-otel-collector-contrib v0.140.2 changes:
  - No changes
- Added [windowsservicereceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/receiver/windowsservicereceiver) into verified distribution

## v0.140.1
- Consumes public solarwinds-otel-collector-contrib v0.140.1 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01401)
- Consumes private solarwinds-otel-collector-contrib v0.140.1 changes:
- Fixed missing journalctl binary in Linux Docker images
- Updates golang to 1.25.5

## v0.140.0
- Consumes public solarwinds-otel-collector-contrib v0.140.0 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01400)
- Consumes private solarwinds-otel-collector-contrib v0.140.0 changes:
  - Updated OpenTelemetry modules to [v1.46.0/v0.140.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.140.0)
- Updated OpenTelemetry packages to v1.46.0/v0.140.0
- Added exporter to playground distribution: [googlecloudstorageexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/exporter/googlecloudstorageexporter)
- Added processor to playground distribution: [unrollprocessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/processor/unrollprocessor)
- Added receivers to playground distribution: [awslambdareceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/receiver/awslambdareceiver), [ciscoosreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/receiver/ciscoosreceiver), [googlecloudpubsubpushreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/receiver/googlecloudpubsubpushreceiver), [icmpcheckreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/receiver/icmpcheckreceiver), [redfishreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/receiver/redfishreceiver), [yanggrpcreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/receiver/yanggrpcreceiver)
- Added connector to playground distribution: [slowsqlconnector](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.140.0/connector/slowsqlconnector)
- Removed deprecated `extension/observer/ecstaskobserver` from all distribution manifests (verified, playground, k8s)

## v0.136.7
- Consumes public solarwinds-otel-collector-contrib v0.136.7 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01367)
- Consumes private solarwinds-otel-collector-contrib v0.136.7 changes:
  - No changes
- Fixed default-config.yaml environment variable syntax to use proper expansion format (${VAR} instead of placeholders)"
- Added NOTICE.md file to all Docker images (Linux and Windows distributions)

## v0.136.6
- Consumes public solarwinds-otel-collector-contrib v0.136.6 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01366)
- Consumes private solarwinds-otel-collector-contrib v0.136.6 changes:
  - No changes
- Uses debian:bookworm-slim as base image for Linux Dockerfiles

## v0.136.5
- Consumes public solarwinds-otel-collector-contrib v0.136.5 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01365)
- Consumes private solarwinds-otel-collector-contrib v0.136.5 changes:
  - Updates golang to 1.25.3
  - Added new `jobengineprocessor`   - processes results from Job Engine
  - Added new `jobengineextension`   - manages jobs in Job Engine through JobEngineService gRPC endpoint
- Updates golang to 1.25.3
- Added extensions to playground distribution: [awsproxy](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/awsproxy), [azureauthextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/azureauthextension), [cgroupruntimeextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/cgroupruntimeextension), [datadogextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/datadogextension), [jaegerremotesampling](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/jaegerremotesampling), [k8sleaderelector](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/k8sleaderelector), [opampcustommessages](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/opampcustommessages), [storage](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/storage), [cfgardenobserver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/observer/cfgardenobserver), [dockerobserver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/observer/dockerobserver), [ecsobserver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/observer/ecsobserver), [ecstaskobserver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/observer/ecstaskobserver), [hostobserver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/observer/hostobserver), [k8sobserver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/observer/k8sobserver), [kafkatopicsobserver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/observer/kafkatopicsobserver), [avrologencodingextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/encoding/avrologencodingextension), [awscloudwatchmetricstreamsencodingextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/encoding/awscloudwatchmetricstreamsencodingextension), [awslogsencodingextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/encoding/awslogsencodingextension), [googlecloudlogentryencodingextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/encoding/googlecloudlogentryencodingextension), [jaegerencodingextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/encoding/jaegerencodingextension), [jsonlogencodingextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/encoding/jsonlogencodingextension), [otlpencodingextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/encoding/otlpencodingextension), [skywalkingencodingextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/encoding/skywalkingencodingextension), [textencodingextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/encoding/textencodingextension), [zipkinencodingextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/extension/encoding/zipkinencodingextension)
- Added exporters to playground distribution: [alertmanagerexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/alertmanagerexporter), [alibabacloudlogserviceexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/alibabacloudlogserviceexporter), [awscloudwatchlogsexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/awscloudwatchlogsexporter), [awsemfexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/awsemfexporter), [awskinesisexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/awskinesisexporter), [awss3exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/awss3exporter), [awsxrayexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/awsxrayexporter), [azureblobexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/azureblobexporter), [azuredataexplorerexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/azuredataexplorerexporter), [azuremonitorexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/azuremonitorexporter), [bmchelixexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/bmchelixexporter), [carbonexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/carbonexporter), [cassandraexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/cassandraexporter), [clickhouseexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/clickhouseexporter), [coralogixexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/coralogixexporter), [datadogexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/datadogexporter), [datasetexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/datasetexporter), [dorisexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/dorisexporter), [elasticsearchexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/elasticsearchexporter), [faroexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/faroexporter), [googlecloudexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/googlecloudexporter), [googlecloudpubsubexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/googlecloudpubsubexporter), [googlemanagedprometheusexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/googlemanagedprometheusexporter), [honeycombmarkerexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/honeycombmarkerexporter), [influxdbexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/influxdbexporter), [kafkaexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/kafkaexporter), [loadbalancingexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/loadbalancingexporter), [logicmonitorexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/logicmonitorexporter), [logzioexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/logzioexporter), [mezmoexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/mezmoexporter), [opensearchexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/opensearchexporter), [otelarrowexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/otelarrowexporter), [prometheusexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/prometheusexporter), [prometheusremotewriteexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/prometheusremotewriteexporter), [pulsarexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/pulsarexporter), [rabbitmqexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/rabbitmqexporter), [sapmexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/sapmexporter), [sematextexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/sematextexporter), [sentryexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/sentryexporter), [signalfxexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/signalfxexporter), [splunkhecexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/splunkhecexporter), [stefexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/stefexporter), [sumologicexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/sumologicexporter), [syslogexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/syslogexporter), [tencentcloudlogserviceexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/tencentcloudlogserviceexporter), [tinybirdexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/tinybirdexporter), [zipkinexporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/exporter/zipkinexporter)
- Added processors to playground distribution: [datadogsemanticsprocessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/processor/datadogsemanticsprocessor), [dnslookupprocessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/processor/dnslookupprocessor), [isolationforestprocessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/processor/isolationforestprocessor), [metricstarttimeprocessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/processor/metricstarttimeprocessor)
- Added receivers to playground distribution: [envoyalsreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/receiver/envoyalsreceiver), [faroreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/receiver/faroreceiver), [gitlabreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/receiver/gitlabreceiver), [huaweicloudcesreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/receiver/huaweicloudcesreceiver), [k8slogreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/receiver/k8slogreceiver), [libhoneyreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/receiver/libhoneyreceiver), [netflowreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/receiver/netflowreceiver), [pprofreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/receiver/pprofreceiver), [receivercreator](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/receiver/receivercreator), [stefreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/receiver/stefreceiver), [tcpcheckreceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/receiver/tcpcheckreceiver), [windowsservicereceiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/receiver/windowsservicereceiver)
- Added connectors to playground distribution: [signaltometricsconnector](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.136.0/connector/signaltometricsconnector)

## v0.136.4
- Consumes public solarwinds-otel-collector-contrib v0.136.4 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01364)
- Consumes private solarwinds-otel-collector-contrib v0.136.4 changes:
  - No changes.

## v0.136.3
- Consumes public solarwinds-otel-collector-contrib v0.136.3 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01363)
- Consumes private solarwinds-otel-collector-contrib v0.136.3 changes:
  - No changes.

## v0.136.2
- Consumes public solarwinds-otel-collector-contrib v0.136.2 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01362)
- Consumes private solarwinds-otel-collector-contrib v0.136.2 changes:
  - No changes.

## v0.136.1
- Consumes public solarwinds-otel-collector-contrib v0.136.1 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01361)
- Consumes private solarwinds-otel-collector-contrib v0.136.1 changes:
  - No changes.

## v0.136.0
- Updates OpenTelemetry packages to v0.136.0/v1.42.0
- Added swok8sdiscovery receiver to all distributions
- Removed components from playground distribution: routingprocessor (use routingconnector), awscloudwatchmetricsreceiver, opencensusreceiver, sapmreceiver
- Updates golang to 1.25.1
- Consumes public solarwinds-otel-collector-contrib v0.136.0 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01360)
- Consumes private solarwinds-otel-collector-contrib v0.136.0 changes:
  - Updates OpenTelemetry packages to v0.136.0/v1.42.0

## v0.131.9
- Updates golang to 1.25.1
- Consumes public solarwinds-otel-collector-contrib v0.131.9 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01319)
- Consumes private solarwinds-otel-collector-contrib v0.131.9 changes:
  - Updates golang to 1.25.1

## v0.131.8
- Consumes public solarwinds-otel-collector-contrib v0.131.8 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01318)
- Consumes private solarwinds-otel-collector-contrib v0.131.8 changes:
  -  No changes.
- Updates integration example templates to fit latest `solarwindsprocessor` changes

## v0.131.7
- Consumes public solarwinds-otel-collector-contrib v0.131.7 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01317)
- Consumes private solarwinds-otel-collector-contrib v0.131.7 changes:
  -  No changes.

## v0.131.6
- Consumes public solarwinds-otel-collector-contrib v0.131.6 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01316)
- Consumes private solarwinds-otel-collector-contrib v0.131.6 changes:
  -  No changes.
- Adds [swok8sworkloadstatusprocessor](https://github.com/solarwinds/solarwinds-otel-collector-contrib/tree/main/processor/swok8sworkloadstatusprocessor) to the `k8s`, `verified` and `playground` distributions.
- Updates golang in _build/go.mod to 1.25.1

## v0.131.5
- No changes, previous release failed to finish properly.

## v0.131.4
- Consumes public solarwinds-otel-collector-contrib v0.131.4 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01314)
- Consumes private solarwinds-otel-collector-contrib v0.131.4 changes:
  - `solarwindsexporter` has been removed as announced (Breaking change)

## v0.131.3
- Updates golang to 1.25.0
- Consumes public solarwinds-otel-collector-contrib v0.131.3 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01313)
- Consumes private solarwinds-otel-collector-contrib v0.131.3 changes:
  - Updates golang to 1.25.0
  - Fixes metadata generation for `hostinfoprocessor`, `hostvolumeprocessor`, `utf8consistencyprocessor`, `uuidprocessor`

## v0.131.2
- Updates golang to 1.24.6
- Adds new `swo.system.processes.count` to the Host monitoring example config
- Uses explicit _mcr.microsoft.com/windows/nanoserver:ltsc{windows version}**-amd64**_ image variant for Windows Dockerfiles
- Consumes public solarwinds-otel-collector-contrib v0.131.2 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01312)

## v0.131.1
- Fix of previous release, which had incorrectly tagged docker images in Dockerhub. No additional changes.

## v0.131.0
- :warning: This version has incorrectly tagged images in Dockerhub, use `v0.131.1` instead.
- Updated OpenTelemetry modules to [v1.37.0/v0.131.0](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.131.0)
- Consumes public solarwinds-otel-collector-contrib v0.131.0 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01310)

## v0.127.9

- Added Host monitoring example config
- Fix CodeQL pipeline
- Consumes public solarwinds-otel-collector-contrib v0.127.9 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01279)

## v0.127.8
- Updates golang to 1.24.5
- Consumes public solarwinds-otel-collector-contrib v0.127.8 dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01278)
- Consumes private solarwinds-otel-collector-contrib v0.127.8 changes:
    - Updates golang to 1.24.5
    - `uuidprocessor` Bios UUID made overridable by configuration. Procesor is now compatible with builder and can be released as part of our distributions.

## v0.127.7
Reintroduce components missing in `v0.127.6`:
- [pprofextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/extension/pprofextension) (k8s distribution)
- [logdedupprocessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/logdedupprocessor) (k8s distribution)
- [zpagesextension](https://github.com/open-telemetry/opentelemetry-collector/tree/main/extension/zpagesextension) (verified distribution)
- [solarwindsprocessor](https://github.com/solarwinds/solarwinds-otel-collector-contrib/tree/main/processor/solarwindsprocessor) (all distributions)

## v0.127.6
- Updated GHA deploy workflow to verify existing Docker images instead of building new ones.
- Removed Docker image building and pushing steps from GHA deploy workflow.

## v0.127.5
- Added `logdedupprocessor` to K8s distribution.
- Added README files to [integration examples](./examples/integrations).
- Updated [README file](README.md) with information about supported integrations.
- Updated E2E tests to use new OTLP exporter and SolarWinds processor.
- Consumes [solarwinds-otel-collector-contrib](https://github.com/solarwinds/solarwinds-otel-collector-contrib) `v0.127.5` dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01275)
- Fixed GHSA-fv92-fjc5-jj9h: mapstructure may leak sensitive information in logs when processing malformed data.

## v0.127.4
- Add [pprofextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/extension/pprofextension) to the `k8s` distribution.
- Add [logdedupprocessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/logdedupprocessor) to the `k8s` distribution.
- Add [solarwindsprocessor](https://github.com/solarwinds/solarwinds-otel-collector-contrib/tree/main/processor) to all distributions.
- Consumes [solarwinds-otel-collector-contrib](https://github.com/solarwinds/solarwinds-otel-collector-contrib) `v0.127.4` dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01274)

## v0.127.3
- Consumes [solarwinds-otel-collector-contrib](https://github.com/solarwinds/solarwinds-otel-collector-contrib) `v0.127.3` dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01273)
- Fixed CVE-2025-22874: Calling Verify with a VerifyOptions.KeyUsages that contains ExtKeyUsageAny unintentionally disabledpolicy validation. This only affected certificate chains which contain policy graphs, which are rather uncommon.

## v0.127.2
- Consumes [solarwinds-otel-collector-contrib](https://github.com/solarwinds/solarwinds-otel-collector-contrib) `v0.127.2` dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01272)
- Added examples of [integration templates](./examples/integrations) compatible with SolarWinds Observability SaaS.

## v0.127.1
- Consumes [solarwinds-otel-collector-contrib](https://github.com/solarwinds/solarwinds-otel-collector-contrib) `v0.127.1` dependencies - [full changelog](https://github.com/solarwinds/solarwinds-otel-collector-contrib/blob/main/CHANGELOG.md#v01271)

## v0.127.0
- Consumes OpenTelemetry Collector dependencies v0.127.0.
- Release process utilizes builder to build the various distributions.
- Dependencies bumped to latest available versions.

## v0.123.7
- Add `routingconnector` to the k8s distribution
- Add `solarwindsentityconnector` to the k8s distribution
- Consumed components from [solarwinds-otel-collector-contrib](https://github.com/solarwinds/solarwinds-otel-collector-contrib) repository. Moved components were removed from this repository but there should be no functional changes.

## v0.123.6
- No changes, previous release failed to finish properly.

## v0.123.5
- No changes, previous release failed to finish properly.

## v0.123.4
- Fixing issues with release of windows docker images.

## v0.123.3
- Publishing `verified` and `playground` docker images.

## v0.123.2
- Moved connection-check code to separate binary. Binary is added to k8s docker images.
- Adds [SolarWinds Kubernetes Workload Type Processor](./processor/swok8sworkloadtypeprocessor/README.md) for annotating metrics with a k8s workload type based on their attributes.

## v0.123.1
- Fix CVE-2025-22872: golang.org/x/net vulnerable to Cross-site Scripting

## v0.123.0
- Consumes OpenTelemetry Collector dependencies v0.123.0.
- SolarWinds exporter is now reported as otlp/solarwinds-<name> in collector's telemetry.

## v0.119.12
- Updates non-opentelemetry dependencies to latest possible version
- Sets metrics scope name to `github.com/solarwinds/solarwinds-otel-collector-releases`

## v0.119.11
- Fix CVE-2025-27144: Uncontrolled Resource Consumption

## v0.119.10
- Ignores any timestamps in all the Kubernetes manifests
- Fix CVE-2025-30204

## v0.119.9
- Fix CVE-2025-29786

## v0.119.8
- Adds ap-01 datacell support

## v0.119.7
- Fix CVE-2025-22866

## v0.119.6
- Updates Go build toolchain to 1.23.6

## v0.119.5
- Updating `swok8sobjectsreceiver` to remove `managedFields` for both PULL and WATCH objects

## v0.119.4
- Updating `swok8sobjectsreceiver` to report changes in other than `status`, `spec`, and `metadata` sections

## v0.119.3
- Adds custom `k8sobjectsreceiver` to notify about what sections in manifest were changed 

## v0.119.2
- Fix CVE-2025-22869
- Fix CVE-2025-22868

## v0.119.1
- Utilizes `pdatatest` for specific E2E tests.
- SolarWinds-specific packages are tagged and can be referenced from other repositories.
- Adds custom `k8seventgenerationprocessor` to transform K8S entities change events to logs.
- Removes opentelemetry-collector wrapper used for corruption prevention as newly introduced `fsync@v0.96.0` solves the issue.

## v0.119.0
- Consumes OpenTelemetry Collector dependencies v0.119.0.

## v0.113.8
- Updates Go build toolchain to 1.23.5.
- Adds [SWO Host Metrics Receiver](./receiver/swohostmetricsreceiver/README.md) for additional Host metrics monitoring.
- Adds connection check functionality to K8s distribution startup.
- Adds Windows architecture for Docker builds.

## v0.113.7
- Adds `without_entity` to [SolarWinds Extension](./extension/solarwindsextension/README.md#getting-started) configuration, so users can opt out of collector entity creation.
- Tags all signals with `entity_creation` attribute, except when without_entity is set on [SolarWinds Extension](./extension/solarwindsextension/README.md#getting-started).

## v0.113.6
- Marks all outgoing telemetry from the [SolarWinds Exporter](./exporter/solarwindsexporter) with
an attribute storing the collector name (`sw.otelcol.collector.name`) as it is configured in the
[SolarWinds Extension](./extension/solarwindsextension/README.md#getting-started).
- The uptime metric used to signal heartbeat is now decorated with `sw.otelcol.collector.version` which contains collector version.

## v0.113.5
Tags released docker images with `latest` tag.

## v0.113.4
Adds optional `resource` configuration parameter for [SolarWinds Extension](./extension/solarwindsextension).

## v0.113.3
Removes `insecure` testing configuration parameter for [SolarWinds Extension](./extension/solarwindsextension).

## v0.113.2
Fixes OTLP port number used for exporting telemetry.

## v0.113.1
Adds [SolarWinds Extension](./extension/solarwindsextension). The [SolarWinds Exporter](./exporter/solarwindsexporter) is now dependent on the extension.

## v0.113.0
Initial version of SolarWinds OpenTelemetry Collector.
The collector provides all available components (receivers, processors, exporters, connectors, providers)
from [opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector/tree/v0.113.0) (version `v0.113.0`) and [opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector/tree/v0.113.0) (version `v0.113.0`).

### Additional details:
- `solarwindsexporter` has been added to easily integrate with **SolarWinds Observability SaaS**. Please read its [documentation](exporter/solarwindsexporter/README.md) to learn more.
