# KDoc reference and example

Use KOT-012 through KOT-016. Keep the summary short. Document the contract, not the signature.

| Tag or syntax | Use |
| --- | --- |
| `[Type]`, `[label][Type]` | Link related declarations |
| `@param` | Parameter or type parameter |
| `@property` | Property, including primary constructor properties |
| `@return` | Non-obvious result contract |
| `@throws` | Documented exceptions and conditions |
| `@constructor` | Constructor behavior |
| `@sample` | Reference a sample function configured in Dokka |
| `@see`, `@since` | Related declarations or actual introduction version |

Illustrative contract (not an existing project API or a verified implementation):

```kotlin
/** Provides device labels by stable identifier. */
public interface DeviceDirectory {
    /**
     * Finds the label of a device.
     *
     * Cancellation stops the suspended operation.
     *
     * @param id Non-empty device identifier.
     * @return Device label, or null if the device does not exist.
     * @throws IllegalArgumentException If id is empty.
     */
    public suspend fun findLabel(id: String): String?
}
```

Use only tags and behavior that apply. Define shorthand, units, error conditions and ownership as necessary. Add samples to project tests where useful. Generation alone does not prove that examples work. For overrides and expect/actual declarations, reuse the authoritative contract. Add target-specific details only when necessary.
