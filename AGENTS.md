# Working on Bitvavo.Net

Use this guide for library development. For code that consumes the library, see the [Bitvavo.Net skill](.claude/skills/Bitvavo-net/SKILL.md). [llms.txt](llms.txt) indexes the rest of the documentation.

## Repository layout

- [Client interfaces](Bitvavo.Net/Interfaces/Clients/) contain public endpoint signatures and XML documentation.
- [Clients](Bitvavo.Net/Clients/) contain the native and Shared API implementations. The Exchange API separates REST and WebSocket, with `ExchangeData`, `Account`, and `Trading` topics.
- [Models](Bitvavo.Net/Objects/Models/), [options](Bitvavo.Net/Objects/Options/), and [enums](Bitvavo.Net/Enums/) define wire models and configuration.
- [Unit tests](Bitvavo.Net.UnitTests/) cover request and response fixtures, socket queries and subscriptions, Shared API capabilities, and example compilation.
- [AI-friendly examples](Examples/ai-friendly/) are standalone consumer programs.

## Build and validation

Run from the repository root with the SDK configured in the [build workflow](.github/workflows/dotnet.yml). See the [library project](Bitvavo.Net/Bitvavo.Net.csproj) for target frameworks and dependencies.

```sh
dotnet restore Bitvavo.Net.sln
dotnet build Bitvavo.Net.sln --no-restore
dotnet test Bitvavo.Net.UnitTests/Bitvavo.Net.UnitTests.csproj --no-build --filter "FullyQualifiedName!~IntegrationTests"
```

Debug builds use a subset of the target frameworks. To check all targets:

```sh
dotnet build Bitvavo.Net/Bitvavo.Net.csproj -p:BuildAllFrameworks=true
```

To compile the consumer examples independently:

```sh
dotnet test Bitvavo.Net.UnitTests/Bitvavo.Net.UnitTests.csproj --filter FullyQualifiedName~AiExampleCompileTests
```

The example test builds the programs. The live REST and WebSocket integration fixtures are disabled by default.

## Implementation conventions

REST and WebSocket clients expose `ExchangeApi`. Route REST methods to the matching topic (`Account`, `ExchangeData`, `Trading`) where available. Check the socket interface for the supported topics (`Account`, `ExchangeData`, `Trading`). Keep the configured `OperatorId` as the default for trading requests that require one. Use the optional endpoint override when supplied.

- Use CRLF line endings.
- Use `IEnumerable<T>` for collection inputs and arrays (`T[]`) for collection outputs and model properties. Preserve existing public signatures.
- Update public interfaces, XML documentation and implementations together. Preserve request metadata, signing, rate limits, cancellation and compatibility across target frameworks.
- Use `SharedApi` for new shared capabilities. Verify capability support and parameter rules against native spot behavior on each transport.
- Register new wire types in [BitvavoSourceGenerationContext](Bitvavo.Net/Converters/BitvavoSourceGenerationContext.cs).
- Extend [RestRequestTests](Bitvavo.Net.UnitTests/RestRequestTests.cs) and the matching [endpoint fixtures](Bitvavo.Net.UnitTests/Endpoints/) when REST behavior changes.
- Test WebSocket queries in [SocketRequestTests](Bitvavo.Net.UnitTests/SocketRequestTests.cs) with the matching [request fixtures](Bitvavo.Net.UnitTests/Socket/).
- Extend [SocketSubscriptionTests](Bitvavo.Net.UnitTests/SocketSubscriptionTests.cs) and the matching [subscription fixtures](Bitvavo.Net.UnitTests/Subscriptions/) for stream changes.

## Naming

Use these terms for new public C# names when they describe the same concept. Preserve Bitvavo's exact field names and values in JSON mappings, requests, and XML documentation.

| Bitvavo term | Library term |
| --- | --- |
| Market or Instrument | Symbol |
| Currency | Asset |
| Amount, Size or Volume denoting a quantity | Quantity |
| Chain | Network |
| Execution or Fill | Trade |
| Commission | Fee |

## Enums

- Use an enum for a bounded set of strings or integers that represent categories or states.
- Use `string` for open-ended network names in parameters and models. Preserve the exact spelling and casing because supported networks change frequently.
- Annotate the enum with `[JsonConverter(typeof(EnumConverter<ENUMTYPE>))]`, replacing `ENUMTYPE` with the enum's name.
- Map each member with `[Map("STRINGORINTVALUE")]`. Quote integer codes too, for example `[Map("1")]`.
- Write each member's XML summary as `["<c>JSONVALUE</c>"] VALUEDESCRIPTION`. Use the exact mapped value, including casing.

## Models

- Use `int` or `long` for whole numbers. Choose the type that covers the field's maximum range.
- Use `DateTime` for timestamps, including those encoded as integers.
- Use `decimal` for any numeric field that can have a fractional part, even when the API sends it as a JSON string.
- Use nullable annotations (`?`) for response properties that may be null, omitted, or empty. A count can usually be non-nullable because zero is a valid count. Use `decimal?` for `LastTradePrice` when no trade price is available, since zero would represent an actual price.
- Use `ArrayConverter<T>` when a JSON array represents a single C# object. Map each position with `[ArrayProperty(index)]`, as in [BitvavoKline.cs](Bitvavo.Net/Objects/Models/BitvavoKline.cs).
- Write each property's XML summary as `["<c>JSONVALUE</c>"] VALUEDESCRIPTION`, using the JSON field name for `JSONVALUE`.

## Endpoints

Keep API-wide serialization defaults in [BitvavoExchange](Bitvavo.Net/BitvavoExchange.cs). Build parameters with `new Parameters(BitvavoExchange._parameterSerializationSettings)`. The default decimal format is a string.

Pass typed values directly to `parameters.Add`. Override serialization when adding a field only if its wire format differs from the applicable defaults.

Make optional API parameters nullable and default them to `null`. End every endpoint signature with `CancellationToken ct = default` and forward `ct` to the underlying call.

Keep parameters in this order, skipping groups that do not apply.

1. Symbol type or product category
2. Symbol
3. ID filters
4. Other value filters
5. Timestamp filters
6. Limit, offset, and other pagination filters
7. Cancellation token

Use `/// <inheritdoc />` on the concrete method. Document the REST interface method with the following template. Include one `<param>` per parameter in signature order, using the C# parameter name in `name` and the exact API field name in `<c>`.

```csharp
/// <summary>
/// ENDPOINT DESCRIPTION
/// <para>
/// Docs:<br />
/// <a href="ENDPOINTDOCUMENTATIONURL" /><br />
/// Endpoint:<br />
/// ENDPOINTMETHOD ENDPOINTPATH<br />
/// </para>
/// </summary>
/// <param name="type">["<c>JSONFIELDNAME</c>"] PARAMETERDESCRIPTION</param>
/// <param name="ct">Cancellation token</param>
```

For WebSocket requests and subscriptions, document the native operation or stream pattern in the endpoint block. Document callback parameters, cancellation and the returned subscription for streams.

## AI documentation ownership

- [SKILL.md](.claude/skills/Bitvavo-net/SKILL.md) covers consumer conventions and links to task-specific references.
- [API surfaces](.claude/skills/Bitvavo-net/references/api-surfaces.md) maps tasks to methods and capabilities. [Usage](.claude/skills/Bitvavo-net/references/usage.md) contains snippets, and [operational considerations](.claude/skills/Bitvavo-net/references/safety.md) covers credentials, live requests, and uncertain outcomes.
- Keep skill links relative. Source and example links are for repository checkouts. The skill references are included under `skills/` in the NuGet package.
