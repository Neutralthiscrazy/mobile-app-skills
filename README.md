# Mobile App Skills

A curated collection of **12 agent skills** for cross-platform mobile development,
shipped as a single installable bundle: `npx -y skills add Neutralthiscrazy/mobile-app-skills`.

Each skill lives in its own subdirectory as `SKILL.md` — Hermes / Claude Code /
Codex / Cursor pick them up automatically under their `<subdir-name>` handle.

## ⚡ Install

```bash
npx -y skills add Neutralthiscrazy/mobile-app-skills
```

This installs **all 12 skills at once** to `~/.agents/skills/` (cross-agent convention).

To target only Hermes:

```bash
npx -y skills add Neutralthiscrazy/mobile-app-skills -a hermes-agent
```

## 📦 Skill catalog

| # | Skill | Coverage | Upstream source |
|---|---|---|---|
| 1 | `react-native-best-practices` | React Native performance (FPS, TTI, bundle, memoization) | Callstack Incubator |
| 2 | `flutter-dev` | Flutter best practices and patterns | minimax AI |
| 3 | `compose-skill` | Jetpack Compose + Compose Multiplatform (MVI/MVVM, Nav3, Hilt, Ktor, Room) | Meet Miyani |
| 4 | `swiftui-expert-skill` | SwiftUI best practices for iOS / macOS | Antoine van der Lee |
| 5 | `update-swiftui-apis` | Scan SwiftUI docs for deprecated APIs and update Expert Skill | Antoine van der Lee |
| 6 | `expo-deployment` | Expo EAS build + submit to App Store / Play | Expo |
| 7 | `push-notifications` | Firebase Cloud Messaging + APNs setup | timequity |
| 8 | `app-store-review` | Apple App Store Review Guidelines check | safaiyeh |
| 9 | `jetpack-compose-adaptive` | Adaptive layouts (phones, tablets, foldables, TV, Auto, XR — Navigation3 Scenes) | Google / Android |
| 10 | `migrate-xml-to-compose` | XML View → Jetpack Compose migration workflow | Google / Android |
| 11 | `navigation-3` | Jetpack Navigation 3 (deep links, scenes, multi-backstacks) | Google / Android |
| 12 | `r8-analyzer` | R8 / ProGuard keep-rule optimization, app size | Google / Android |

Coverage matrix:

| Platform | Skills |
|---|---|
| **React Native** | react-native-best-practices |
| **Flutter** | flutter-dev |
| **Kotlin / Compose (Android)** | compose-skill, jetpack-compose-adaptive, migrate-xml-to-compose, navigation-3, r8-analyzer |
| **Swift / SwiftUI (iOS/macOS)** | swiftui-expert-skill, update-swiftui-apis |
| **Cross-platform / tooling** | expo-deployment, push-notifications, app-store-review |

## ⚖️ Licensing

This bundle is MIT licensed (wrapper), with **each SKILL.md retaining its
original upstream license** — see [ATTRIBUTIONS.md](./ATTRIBUTIONS.md).

| License | # of skills | Vendored from |
|---|---:|---|
| MIT | 8 | Callstack, MiniMaxAI, Meet-Miyani, AvdLee, Expo, timequity, safaiyeh |
| Apache-2.0 | 4 | Google / Android Open Source Project |

## ❌ Not vendored

These were considered and **deliberately excluded** to keep the pack clean:

- `chrisbanes/skills/kotlin-multiplatform-expect-actual` — narrow **subset** of `compose-skill` (dropped).
- `blammectrappora/app-icon-generator` — **no upstream LICENSE** declared (Pitfall 9 risk).
- `android/skills/build/agp/agp-9-upgrade`, `camera/camera1-to-camerax`,
  `device-ai/appfunctions`, `devtools/android-cli`, `identity/verified-email`,
  `jetpack-compose/styles` — niche tooling, deliberately excluded to keep scope
  on **design/architecture**, not one-off migration recipes.

## 🔄 Updating from upstream

```bash
git clone https://github.com/Neutralthiscrazy/mobile-app-skills
cd mobile-app-skills
# refresh a single skill
curl -sL "https://raw.githubusercontent.com/<owner>/<repo>/main/<path>/SKILL.md" \
  | sed 's/^name: <upstream-name>$/name: <local-subdir-name>/' \
  > <local-skill>/SKILL.md
# verify all 12 still match
for d in */; do [ "$(awk '/^name:/{print $2;exit}' $d/SKILL.md)" = "${d%/}" ] || echo MISMATCH $d; done
```

## 🤝 Contributing

Issues + PRs are welcome at https://github.com/Neutralthiscrazy/mobile-app-skills
for:

- Adding a new skill (must have **explicit upstream LICENSE**, MIT/Apache/BSD)
- Fixing stale upstream copies
- Adding cross-platform skills (Ionic / .NET MAUI / Capacitor)

Skill format follows the [Agent Skills open spec](https://agentskills.io).
