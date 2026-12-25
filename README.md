# Nila AI — Basic V1

**Developer:** THULASI DOSS  
**Target:** Android 12+  
**Status:** Planning / initial repository setup; no APK has been built.

## Goal
Create a fast, clean, personal Android AI assistant using [Freedive](https://github.com/LarryWg/freedive) as the starting point, subject to source review and license obligations. Preserve existing supported features where feasible; customize branding and interaction.

## Basic V1 scope
- App identity: Nila AI; developer credit THULASI DOSS.
- Cute original mascot with smooth top-edge entrance.
- Compact floating input bar; mic mute/unmute always visible; send button visible only when non-empty text is entered; input expands with content.
- Voice commands and multilingual Tamil, Tanglish, English and Hindi interaction, subject to available speech engines.
- App launch and on-screen assistive actions with explicit Android permissions and user-visible control.
- Read visible screen text when requested and permitted.
- Start a phone call to a named contact or number with appropriate Android permissions.
- Keep supported existing provider connection options; do not assume ChatGPT Plus includes OpenAI API credits.
- Prioritize low latency, low battery use, and graceful failure.

## Engineering and safety notes
- Android restrictions apply to background microphone use, force-stopped apps, accessibility, overlays, and call control.
- Never commit API keys, tokens, or credentials.
- Review Freedive's upstream code and licensing before importing source; retain required copyright notices.
- Do not claim identical PC Skydive capabilities without feature-by-feature verification.

## Next steps
1. Inspect upstream Freedive source, build variants, dependencies and licenses.
2. Import a compatible Android source baseline with attribution.
3. Implement Nila branding and floating UI on a dedicated development branch.
4. Configure Android CI build, run compilation, then test on a real device.

**Build verification:** Not started. **APK:** Not available yet.
