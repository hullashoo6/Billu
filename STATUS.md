# Engineering status

## 14 December 2026 · CP046

The Android experiments combine Vosk with a selective second pass for bounded read-only questions. An accelerated ARM64 path checks CPU features. Device testing is ongoing. A synthetic comparison is not proof of consumer performance. The QA recovery probe uses a disposable transfer and injected failures.

The historical corpus audit found that some bystander examples lacked the context needed to distinguish overheard speech from a command. A separate review candidate quarantines uncertain examples. It has not been used to train a production model.

Next priorities include reproducible engine tests, live response time, robust recovery and independent Hindi review. Do not infer a trained model update from source changes.

The public source tree passed 49 engine JVM tests locally with Gradle 9.3.1. The full Android distribution requires separate dependencies. Changes here need explicit review and integration into the maintained Android project. No automatic deployment runs on push.
