# Engineering status

## 14 December 2026 · CP046

The Android experiments combine Vosk with a selective second pass for bounded read-only questions. An accelerated ARM64 path checks CPU features. Device testing is ongoing. A synthetic comparison is not proof of consumer performance. The QA recovery probe uses a disposable transfer and injected failures.

The historical corpus audit found that some bystander examples lacked the context needed to distinguish overheard speech from a command. A separate review candidate quarantines uncertain examples. It has not been used to train a production model.

Next priorities include reproducible engine tests, live response time, robust recovery and independent Hindi review. Do not infer a trained model update from source changes.

The public source tree passed 49 engine JVM tests locally with Gradle 9.3.1. The full Android distribution requires separate dependencies. Changes here need explicit review and integration into the maintained Android project. No automatic deployment runs on push.

## CP046b · 14 December 2026

A scheduled verification job disappeared on a Samsung reboot. Billu now checks staged files on boot, package replacement and launch. The update and launch recovered the existing fully downloaded test file. Partial download recovery over a real network after reboot requires separate verification. OfflineRecovery46 is a disposable fixture requiring device-owner authorization for any reboot.

On four generated Hindi questions repeated twice in alternating order, the accelerated ARM64 decoder reduced median recognition time from 6.259 to 4.790 seconds on Samsung and 4.925 to 3.457 seconds on Lava. Both modes completed 6 of 8 attempts on Samsung and 8 of 8 on Lava. The first date on Samsung was held. These measurements are for the decoder comparison, not end-to-end human acceptance. Test further with independent speakers. No production release.

## CP046b Samsung recovery | 14 December 2026

Samsung passed the second reboot test. After deliberate removal of the scheduled job, automatic verification of a fully staged file finished before UI launch. The instrumented check passed and confirmed the previous file and verified copy matched the pinned digest. Injected failure cases covered a wrong digest, loader failure and stale trial marker. A healthy trial was accepted. Actual partial HTTP resumption across reboot and a real failed production upgrade remain unverified. The Samsung model was staged by USB after the network attempt stalled.

## CP047 | 14 December 2026

A read-only family repair parser now runs before V5 on ordinary non-pending turns. It can echo a corrected relationship, request clarification, cancel or offer guidance. It supplies no contacts, dialing or execution authority. Ambiguous kin terms can require clarification despite a matching provisional class. Other routes and pending dialogue still require separate testing.

Private Android build with matching source passed :app:testDebugUnitTest, :app:assembleDebug and :app:assembleDebugAndroidTest with -PlavaCompact=true. FamilyRepairTest checks 72 generated development inputs and boundary cases. The Names47 instrumentation fixture compares generated names and optional controlled PCM with free Vosk and VaaniFast on a configured test device. No external audio, contact information or weights included here. Only use synthetic or explicitly permitted data. Clear the private test cache after inspection. No release or live-call acceptance.

## CP048 | 15 December 2026

Billu is a conversational tomcat with phone abilities. Common conversational turns and direct dance and run requests get a separate route on ordinary non-pending turns. Short context expires after 45 seconds. Local authored vocabulary includes 298 forms across 30 topics. No model retraining. Keep automatic contact selection disabled.
Volume-up and max requests now target media, ringtone, voice call, alarm and system, with notification exclusion and readback. One Lava physical test reached the requested levels and restored the original settings. Linked controls and other phones require separate validation.
43 JVM tests and two instrumented tests passed on the corresponding private build. Generated speech route counts in order volume /6, tricks /4, social /4 and control cases /4 were [5, 3, 3, 4] then [6, 4, 4, 4]. Control cases score route classification only. Reused development phrases, no human recognition rate implied. Main character stage 94 to 126 dp, quick view 64 to 84 dp. Revised lighting, posture and motion. No commercial release.

## CP049 | 15 December 2026 | CP06 partial
Local dialogue state composes replies using up to three preferences, a correction, mood and cause across short exchanges. Two minutes of inactivity ends recall. Forget clears these slots only, not existing transcript history. Keep pending tasks and mimic separate. No model training. Regional greetings and moods, Hinglish, three rotating jokes, listening and recovery replies are limited authored coverage. Ginger rig uses coordinated gaze, attentive ears, chest and idle jaw offsets, reduced ambient light and stronger rim on existing fur. No new mesh or fur asset. Test continuous motion and sustained frame time.
49 app JVM tests passed including six conversation tests. Compare live speech separately. BilluTurnCount debug events final, asr_miss and route_fallback contain labels only and miss some failure modes. No human fallback improvement claim.

## CP049b | 15 December 2026 | CP06 partial
Owner-reported live speech on Lava, one speaker, build and ASR transcript unknown. Two everyday turns. Greeting plus what are you doing got only Namaste, partial. Standalone what are you doing got an appropriate answer. Strict missed goal 1/2, generic fallback 0/2. No evidence of a population rate. Keep owner utterances out of training.
Added complete greeting-question recognition and preference for a fuller doing question over greeting-only readings. No inference from hello alone. 51 JVM tests including 8 conversation tests. Recheck both turns aloud on CP049b including natural pauses. If recognition ends on hello alone, inspect endpoint timing. Never claim measured speech reduction from typed tests. Retain H015 CP049 tests and all limitations.
