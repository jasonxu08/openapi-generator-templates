# openapi-generator-templates

Custom templates for the OpenAPI Generator 7.12.0 `csharp` / `generichost` generator.

Only what a runtime library or a source generator cannot do lives here (6 files, everything else is the stock template of the jar):

| Template | Customizations |
|---|---|
| `api.mustache` | C02/C03 DTO-returning `<Op>Async` and `<Op>NativeAsync`, C06 repeated array query keys, C08/C17/C18 multipart requests |
| `ClientUtils.mustache` | C07 `ParameterToString` for any `IEnumerable`, C18 `NamedFileStream` |
| `Option.mustache` | C10 `Option<T>(null)` is "not set" |
| `modelGeneric.mustache` | C11 optional property getter returns `.Value` |
| `modelEnum.mustache` | C14 Newtonsoft enum attributes |
| `JsonConverter.mustache` | C19 optional inline-enum guard |

Moved out of the templates into the Solution Package (`src/OpenApi`) and the build glue:

| Customization | Now |
|---|---|
| C01 client facade, C12 second constructor | `DNV.OpenApi.SourceGen` (source generator) |
| C05 base path, C09 `HttpOperationException`, C13 `DateOnly` | `DNV.OpenApi.ClientRuntime` (HttpClient handlers, JSON converters) |
| C15 AOT type info | generator option `useSourceGeneration: true` |
| C04, C16 | dropped (stock behaviour) |

`build-glue/Directory.Build.props.template` is copied next to every generated client (`<output>/Directory.Build.props`, replace `__CLIENT_NAME__` with the `clientName` option) and adds the two library references.
See `docs/template-migration-report.md` in the parent repository.
