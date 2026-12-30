# Configuration that fails clearly

Trace a setting from its deployment source through startup to the code that uses it. Read the project's provider order and environment overrides before editing a defaults file. An override can explain why a staging change appeared to do nothing. Check the effective non-secret value, not a dump of all configuration.

Keep values that vary by deployment in configuration. Keep fixed business invariants in the domain. For related settings, bind one feature section to typed options, declare units and validate them together. A lone constant doesn't need a settings service.

For example, the shipping client has a 10-second request budget. Its file sets `Shipping:TimeoutSeconds` to 3, but staging overrides it to 30. If the agreed range is 1–8 seconds, reject 30 at startup with the setting name and permitted range. Fix the override, not the validation. Never silently replace an invalid value with a fallback. Use live reload only if the consumer can safely adopt a complete, validated update; otherwise document the restart requirement.

Keep credentials in the project's approved secret source. A missing required credential should stop startup without printing its value. Verify the corrected deployment honors 3 seconds against a deliberately slow test endpoint, then remove the credential in an isolated environment and inspect the failure message for leaks.

[Configuration providers](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/) · [Options validation](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options)
