---
name: playstore-android-native
description: >
  Guide and review the step-by-step preparation of a native Android (Java/Kotlin) project for
  Google Play Store release. Covers keystore generation, signing configuration, ProGuard/R8,
  and AAB build. Use when the user wants to publish, release, deploy, or prepare a native Android
  app for Play Store, or when they mention "bundleRelease", "release signing", or "play store android".
---

# Play Store Release — Android Native

Prepare a native Android (Java/Kotlin) project to build a signed Android App Bundle (AAB) ready for Google Play Store.

## Workflow Overview

| Step | Action | Key file |
|------|--------|----------|
| 1 | Generate upload keystore | `upload-keystore.jks` |
| 2 | Create credentials file | `keystore.properties` |
| 3 | Configure signing in Gradle | `app/build.gradle.kts` |
| 4 | Configure ProGuard / R8 | `app/proguard-rules.pro` |
| 5 | Build release AAB | CLI |
| 6 | Verify output | CLI + checklist |

---

## Step 1 — Generate Upload Keystore

```bash
keytool -genkeypair \
  -alias upload \
  -keyalg RSA -keysize 2048 \
  -validity 10000 \
  -storetype PKCS12 \
  -keystore upload-keystore.jks
```

Rules:
- `-validity 10000` = ~27 years. Google requires validity beyond Oct 22 2033.
- `-storetype PKCS12` — industry standard, avoids JKS migration warnings.
- With PKCS12, store password and key password **must be identical**.
- Store the `.jks` outside version control. Recommended: `~/.android/keystores/` or a secrets manager.

---

## Step 2 — Create Credentials File

Create `keystore.properties` in the project root (must NOT be committed):

```properties
storePassword=<your-store-password>
keyPassword=<your-key-password>
keyAlias=upload
storeFile=<absolute-or-relative-path-to-upload-keystore.jks>
```

Add to `.gitignore`:

```gitignore
keystore.properties
*.jks
*.keystore
local.properties
```

---

## Step 3 — Configure Signing in Gradle

### Kotlin DSL (`app/build.gradle.kts`)

```kotlin
import java.util.Properties
import java.io.FileInputStream

val keystoreProperties = Properties().apply {
    val file = rootProject.file("keystore.properties")
    if (file.exists()) load(FileInputStream(file))
}

android {
    signingConfigs {
        create("release") {
            keyAlias = keystoreProperties["keyAlias"] as String
            keyPassword = keystoreProperties["keyPassword"] as String
            storeFile = file(keystoreProperties["storeFile"] as String)
            storePassword = keystoreProperties["storePassword"] as String
        }
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            signingConfig = signingConfigs.getByName("release")
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

### Groovy DSL (`app/build.gradle`)

```groovy
def keystorePropertiesFile = rootProject.file("keystore.properties")
def keystoreProperties = new Properties()
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}

android {
    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile file(keystoreProperties['storeFile'])
            storePassword keystoreProperties['storePassword']
        }
    }

    buildTypes {
        release {
            minifyEnabled true
            shrinkResources true
            signingConfig signingConfigs.release
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

**Version management**: set `versionCode` and `versionName` directly in the `defaultConfig` block:

```kotlin
android {
    defaultConfig {
        versionCode = 1
        versionName = "1.0.0"
    }
}
```

---

## Step 4 — ProGuard / R8

In native Android, R8 is NOT enabled by default — you must explicitly set `isMinifyEnabled = true`. Create or edit `app/proguard-rules.pro`:

```proguard
# Kotlin
-keep class kotlin.Metadata { *; }
-dontwarn kotlin.**

# Coroutines
-keepnames class kotlinx.coroutines.internal.MainDispatcherFactory {}
-keepnames class kotlinx.coroutines.CoroutineExceptionHandler {}
-keepclassmembers class kotlinx.coroutines.** { volatile <fields>; }

# Kotlin Serialization
-keepattributes *Annotation*, InnerClasses
-dontnote kotlinx.serialization.AnnotationsKt
-keepclassmembers class kotlinx.serialization.json.** { *** Companion; }
-keep,includedescriptorclasses class **$$serializer { *; }
-keepclassmembers class * {
    @kotlinx.serialization.Serializable *;
}

# Retrofit
-keepattributes Signature, Exceptions
-keep class retrofit2.** { *; }
-keepclasseswithmembers class * {
    @retrofit2.http.* <methods>;
}

# OkHttp
-dontwarn okhttp3.**
-dontwarn okio.**
-keep class okhttp3.** { *; }

# Gson
-keep class * extends com.google.gson.TypeAdapter
-keep class * implements com.google.gson.TypeAdapterFactory
-keep class * implements com.google.gson.JsonSerializer
-keep class * implements com.google.gson.JsonDeserializer
-keepclassmembers,allowobfuscation class * {
    @com.google.gson.annotations.SerializedName <fields>;
}
```

---

## Step 5 — Build Release AAB

```bash
./gradlew bundleRelease
```

Useful flags:
- `./gradlew bundleRelease --stacktrace` — full stack trace on errors.
- `./gradlew bundleRelease -Pandroid.injected.signing.store.file=...` — override signing via CLI.
- `./gradlew clean bundleRelease` — clean before building.

Output: `app/build/outputs/bundle/release/app-release.aab`

---

## Step 6 — Verification Checklist

Run these checks before uploading:

```bash
# 1. Verify AAB exists
ls -lh app/build/outputs/bundle/release/app-release.aab

# 2. Verify signing
jarsigner -verify -verbose -certs app/build/outputs/bundle/release/app-release.aab

# 3. Check the signing certificate alias
keytool -printcert -jarfile app/build/outputs/bundle/release/app-release.aab

# 4. Verify versionCode (requires bundletool)
bundletool dump manifest --bundle=app/build/outputs/bundle/release/app-release.aab \
  | grep -E "versionCode|versionName"
```

Checklist:
- [ ] AAB signed with **upload** key (not debug)
- [ ] `versionCode` is higher than the previous upload
- [ ] `versionName` matches intended release
- [ ] `keystore.properties` and `*.jks` are in `.gitignore`
- [ ] `isMinifyEnabled = true` in release build type
- [ ] `isShrinkResources = true` in release build type
- [ ] ProGuard rules cover all reflection-heavy libraries

---

## Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Missing class: ...` during R8 | R8 strips classes used via reflection | Add `-keep` rules to `proguard-rules.pro` |
| `NoSuchMethodError` or no-args constructor crash | R8 removed constructor needed by serialization | Add `-keep` rule for the affected data class |
| Serialization crash at runtime | `@Serializable` classes stripped by R8 | Add kotlinx-serialization ProGuard rules |
| `Lint found errors` blocking release | Lint `abortOnError` is true by default | Fix lint issues or set `abortOnError = false` in `lint {}` block |
| APK rejected: "debug certificate" | Built without release signing config | Verify `signingConfig` in `buildTypes.release` |

---

## Gotchas

1. **`isMinifyEnabled` vs `minifyEnabled`** — Kotlin DSL uses `isMinifyEnabled` (with `is` prefix). Groovy uses `minifyEnabled`. Mixing them up causes a silent no-op (no minification).

2. **`isShrinkResources` requires `isMinifyEnabled`** — Resource shrinking only works when code minification is also enabled. Enabling it alone has no effect and may cause build warnings.

3. **Java 17 compatibility** — AGP 8+ requires Java 17. Set in `gradle.properties`:
   ```properties
   org.gradle.java.home=/path/to/java17
   ```
   Or configure in `build.gradle.kts`:
   ```kotlin
   compileOptions {
       sourceCompatibility = JavaVersion.VERSION_17
       targetCompatibility = JavaVersion.VERSION_17
   }
   ```

4. **Signing config order matters** — `signingConfigs` block must appear before `buildTypes` block in Gradle. Otherwise, the release build type cannot reference it.

5. **App Signing by Google Play** — Google re-signs your app with their key. The keystore you generate is the **upload key** only. If you lose it, you can request a reset through the Play Console.

6. **`local.properties` should not be committed** — It contains SDK path specific to the developer's machine. Always add to `.gitignore`.
