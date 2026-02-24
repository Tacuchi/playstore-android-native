# playstore-android-native

Agent skill to guide the preparation of a **native Android (Java/Kotlin)** project for Google Play Store release.

## What it covers

- Gradle DSL detection (Groovy vs Kotlin DSL) and correct property names
- Upload keystore generation (PKCS12)
- Signing configuration with `keystore.properties`
- ProGuard/R8 rules by dependency (Retrofit, Gson, kotlinx.serialization, etc.)
- Product flavor-aware builds
- AAB build and verification

## Install

```bash
npx skills add Tacuchi/playstore-android-native
```

## Compatibility

Works with any agent that supports the [Agent Skills](https://skills.sh/) standard, including:

- [Warp](https://www.warp.dev/)
- [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code)
- [Cursor](https://www.cursor.com/)
- [Windsurf](https://windsurf.com/)
- [GitHub Copilot](https://github.com/features/copilot)

## License

[MIT](LICENSE)
