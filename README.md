# Instrument Components Siglent drivers

This source builds the **0.4.0-alpha.4** prerelease with the matching SDK. Physical hardware verification remains pending. [Alpha.4 integration and commissioning](https://github.com/josh-hemphill/instrument-components/blob/v0.4.0-alpha.4/docs/releases/0.4.0-alpha.4/INTEGRATION.md)

**0.4.0-alpha.3** is published for Rust and .NET. Use the matching Instrument
Components SDK. Physical hardware verification is pending. [GitHub prerelease](https://github.com/josh-hemphill/instrument-components-siglent/releases/tag/driver-v0.4.0-alpha.3)

## Install alpha.4 when published

```sh
cargo add instrument-driver-siglent@=0.4.0-alpha.4
dotnet add package InstrumentComponents.Drivers.Siglent --version "[0.4.0-alpha.4]"
```

Register the selected factories explicitly. See the [alpha.4 integration handoff](https://github.com/josh-hemphill/instrument-components/blob/latest/docs/releases/0.4.0-alpha.4/INTEGRATION.md)
for the package versions, application checks and release evidence.

Models and aliases are passive hints carried forward from main commit
`5eb92b17f775d326e5a3542ee40855b156321745`: SDG2042X, SDS1104X-E, SPD3303X, SSA3021X.
See `provenance/identities.json` for every manufacturer alias and the source
resolution, and `provenance/source.json` for frozen source hashes. A hint is not
a claim that every listed model implements these commands.

Applications explicitly register `sync_factories` / `native_factories` in Rust,
or `Drivers.Factories` / `Drivers.NativeFactories` in C#. Connector ownership,
serialization, cancellation, recovery and class views use the public SDK. No
runtime assembly loading, reflection activation, or core registry installation
is required. Multiple class views share the same opened handle. Factories have
one canonical identity for equivalent aliases.

Supported channel IDs are inherited hints, not complete physical inventories.
Supply and generator outputs are unknown by default: metadata channel count and
checked shutdown are unavailable. Pass immutable `InventoryBinding` values keyed
by driver ID before opening a factory to declare the actual complete inventory.
Supply bindings can use sparse channel IDs. The modeled generator has one
unchanneled output; it cannot safely represent multi-output shutdown. An unknown
or multi-output setup must not claim checked shutdown from this model.

Shutdown disables every declared output and executes class-specific stop,
open-all or continuous-off actions, attempting all actions despite failures.
It never implies reset. DMM/counter/power-meter output-off is a no-op for their
modeled outputs. Temperature results default to Unknown physical units, also
through Read/Fetch; no Celsius assumption or unit configuration command is sent.
Generic remote-sense enable/disable maps Internal to OFF and External to ON,
following the legacy source documentation.

`profiles.json` is the production wire plan. `cases.json` is a separately
specified golden traffic/value corpus; its generation never reads production
plans. Generated Rust/C# files contain static data and require no runtime JSON.
`provenance/operation-coverage.json` joins behavior to the shared case IDs.
`provenance/source/` is historical audit evidence, excluded from production
packages. The SDK TestKit and Tokio consumers are development-only dependencies.

The alpha.3 release passed fresh public-package consumer tests on Linux and Windows x64 with .NET 8 and 10.

For pre-publication development, CI also uses checksummed release-form SDK archives from
a pinned main workflow. The consumer job checks out only this repository and
resolves exact versioned SDK dependencies from fresh verified development feeds.
This is explicitly bootstrap validation, not public registry availability.
`instrument-driver verify-package` builds generated-source and packed consumers,
runs Rust default and async modes, and publishes and executes .NET Native AOT
with all four frontends on Linux/Windows x64 and net8.0/net10.0. It also requires
the intentional trimming-warning probe to fail. No hardware access occurs.

Core applications that do not select this package need none of its artifacts.
Release tags are immutable. A subsequent release needs a new version, matching SDK pins, passing native gates and council review.

## Connection-specific inventories

Use a `ConnectionBinding` containing the canonical driver ID, exact endpoint and inventory. C# accepts `connections:` in `Drivers.Factories`/`NativeFactories`. Rust exports `sync_factories_for_connections`, `native_factories_for_connections` and `combined_factories_for_connections`. All bindings are frozen and validated before IO. Two endpoints may use the same driver with different inventories. Unknown output inventory never inherits another endpoint's complete output list. Model-wide defaults remain available separately. Unknown driver IDs and normalized duplicate endpoints fail explicitly.

The committed exact wire cases now execute through endpoint bindings, including sparse channel IDs, per-operation transport failures and closed-handle checks. Source evidence remains distinct from physical evidence. All model hints in this repository are in initial scope; physical validation is pending.

## Release verification

Use the exact matching SDK version. The
[five-vendor public composition](https://github.com/josh-hemphill/instrument-components-keysight/actions/runs/48018322119)
executed the released drivers together. Model and operation support still
depends on the configured endpoint and transport.
