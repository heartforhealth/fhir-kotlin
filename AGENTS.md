# fhir-kotlin

`:lib` models a subset of FHIR resources as serializable Kotlin data classes.
Changes can affect both Kotlin callers and the JSON they exchange.

## Changing a resource

- Check the package before editing `ObservationDefinition`. R4 has
  `qualifiedInterval` and R5 has `qualifiedValue`. The existing
  `ObservationDefinitionTest` imports R5, so add explicit R4 coverage for R4 changes.
- Look for shared types in the `fhir-base-kotlin` API dependency before defining
  one locally. Import `io.h4h.fhir.r4.base.Annotation` explicitly for FHIR notes
  to avoid resolving to `kotlin.Annotation`.
- Keep FHIR choice fields distinct in JSON. For example, `Observation` and
  `ObservationComponent` both expose `valueQuantity` and `valueString`. Check
  both when changing a value type.
- Where enums use both `@SerialName` and `@JsonProperty`, keep the FHIR code
  identical in both. In `Appointment.kt`, `CHECKEDIN` maps to `checked-in`.

## Verifying a change

`SerializerTest` ignores unknown JSON keys. Its `kotlinxDeserializeSerializeResource`
helper can pass even if a field disappears. Use a synthetic fixture in
`lib/src/test/resources`, assert the decoded value, then check the exact key
and value in the encoded JSON. See `ObservationTest` for an example of checking
a nested annotation after decoding.

Run from the repository root, using `.\gradlew.bat` on Windows.

```sh
./gradlew :lib:test --tests 'io.h4h.fhir.ObservationTest'
./gradlew :lib:test
```
