# Billu

Billu is a Hindi voice assistant for people who may be using a smartphone for the first time. It targets affordable Android phones. The goal is to let someone ask for help in everyday speech without reading menus.

## Start here

Read [AGENTS.md](AGENTS.md) before proposing a change. See [STATUS.md](STATUS.md) for the current engineering scope. This is a source snapshot for review and collaboration. It is not a consumer release.

| Path | Contents |
| --- | --- |
| engine | Kotlin intent recognition, arithmetic, dialogue state and action policies |
| app/src/main | Android UI, native command handlers, offline speech and recovery |
| app/src/test | JVM tests for routing, voice handling and diagnostics |
| app/src/androidTest | Selected device probes using generated speech and isolated test files |
| tools/vaani | Accelerated ARM64 JNI bridge for a separate whisper.cpp checkout |

## Run the engine tests

Use JDK 17 or newer and Gradle 9.3.1. The distribution checksum is in gradle/wrapper/gradle-wrapper.properties. From this folder run the following with Gradle installed.

~~~sh
gradle :engine:test
~~~

The shared build configures Android plugins. An Android SDK and access to the declared dependency repositories may be required. The engine itself is pure Kotlin. Test results appear under engine/build/test-results/test.

## Android dependencies

Full app assembly and device acceptance require separately provisioned resources. This repository omits trained weights, speech and animation assets, prebuilt JNI libraries, the local sherpa-onnx 1.12.14 AAR, signing files, raw recordings, private data and the original project histories. Do not claim a fresh clone builds a working APK. The ARM64 bridge targets whisper.cpp revision 4979e04f5dcaccb36057e059bbaed8a2f5288315 in a sibling whisper-android directory. ARM extensions require runtime compatibility checks. Keep the standard decoder available.

No third-party model or asset distribution rights are granted by this repository. Do not upload private material in issues or pull requests.
