# ADR 003: React Native for Cross-Platform Mobile Apps

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** Mobile Lead, Product Manager

## Context
Humein Android aur iOS dono par smooth 60fps vertical video scrolling, fast camera/gallery upload, aur Over-The-Air (OTA) UI updates chahiye, jabki engineering team size lean hai aur web client ke saath logic share karna beneficial hai.

## Decision
Hum **React Native (New Architecture — JSI/Fabric)** aur TypeScript ka use karenge.

### Rationale
- **Code & Talent Reuse:** Web frontend aur backend API types (TypeScript) ke saath business logic, validation, aur state management share ho sakta hai.
- **Native Video & Camera Control:** Native video players (`react-native-video` / ExoPlayer / AVPlayer) aur background upload modules ke saath direct JSI bridge milta hai.
- **OTA Updates:** Minor bug fixes aur UI adjustments bina App Store / Play Store review delay ke push kiye ja sakte hain.
- **Hiring & Ecosystem:** India aur global market mein React/TypeScript developers ka talent pool bada aur easily available hai.

## Consequences
- **Positive:** Fast cross-platform delivery, shared TypeScript types, aur rapid bug-fix cycles.
- **Negative:** Heavy video preloading aur gesture animations ke liye native Android/iOS memory profiling zaroori hogi.
- **Mitigation:** Recycler-based list virtualization (`FlashList`) aur strict video player instance pooling implement ki jayegi.
