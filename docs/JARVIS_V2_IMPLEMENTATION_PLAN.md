# JARVIS V2 — implementation and release gates

## Release rule
- User approved development with START.
- Source validation runs on pushes; signed APK build is manual-dispatch only and requires a separate explicit APK approval.
- STOP halts work and preserves the exact checkpoint.

## Product target
Build a genuinely new JARVIS application, not a recolour of the existing Orbit dashboard. Preserve existing working Brain services, account/cloud integration, safety policies, editing capability and user data while replacing the presentation layer.

## Workstreams and acceptance
1. **New UI:** new information architecture, original futuristic visual language, responsive screens, gesture/swipe navigation, animated system status and consistent controls.
2. **Core Brain:** single-model execution, intent understanding, planning, validation, approvals, cancellation, recovery and observable task status.
3. **Memory/Learning:** working, episodic, semantic, procedural and graph memory; relevant retrieval, retention controls and regression tests.
4. **Action/Multimodal:** safe action dispatch, screen understanding, media/file context, permissions and explainable outcomes.
5. **Voice:** Tamil/English input, truthful wake-word capability reporting, TTS, barge-in, interruption, foreground lifecycle and privacy-safe behavior.
6. **Editing Studio:** import/reference, ranges, trim/concatenate, audio, captions, titles, visual adjustments, aspect ratios, speed, export, progress and cancellation; clearly disclose unsupported effects.
7. **Cloud/account:** authentication, sessions, one-model-per-request routing, usage limits, health and network error handling.
8. **Quality:** unit/cloud tests, lint, instrumentation where practical, accessibility, API compatibility and real-device checks.

## Hard requirements
- Every visible control performs its advertised action or is clearly marked unavailable.
- Do not remove working Brain, cloud, editing or safety features to simplify the UI.
- Exactly one suitable model per request; no hidden fan-out or automatic provider fallback.
- Banking/payment automation remains hard-blocked.
- Never silently upload microphone audio to a network recognizer.
- Do not claim full editing or Brain readiness without test evidence.
- APK signing/build/artifact release requires explicit user approval after development review.

## Initial audit — 2026-11-28
- Previous integrated APK run `46160408779` passed cloud validation, Android tests, permanent signing, APK build and artifact upload. It is not the requested V2 APK.
- Existing home screen `JarvisHomeScreen.kt` uses the old Orbit/orb and top-tab presentation.
- `WakeWordDetector` only creates Android's on-device recognizer. Devices without an installed on-device service stop listening and show a toast. A clear manual voice-input fallback is needed.
- Brain code is spread across `core/agent`, `core/memory`, `core/llm`, `core/voice`, `actions` and services; unit tests do not prove end-to-end device readiness.
- `Media3TimelineEngine` and `ReverseEngineeringScreen` provide a base for editing; advanced CapCut-equivalent features remain incomplete and require device verification.
