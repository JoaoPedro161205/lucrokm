# LucroKm

App Android nativo (Kotlin + Jetpack Compose) que mostra lucro líquido por km
em overlay durante chamadas de corrida, com alerta de zonas configuradas pelo usuário.

## Fase 1 — concluída

- minSdk 26 / targetSdk 34 / compileSdk 34
- Pacotes: `service/`, `overlay/`, `data/`, `domain/`, `ui/`, `billing/`
- Permissões no Manifest: `SYSTEM_ALERT_WINDOW`, `ACCESS_FINE_LOCATION`,
  `ACCESS_COARSE_LOCATION`, `FOREGROUND_SERVICE`
- Compose na tela de configuração (`MainActivity`)
- Stubs de `RideMonitorService` e `OverlayService` (implementação nas Fases 2 e 3)

## Requisitos

- [Android Studio](https://developer.android.com/studio) Hedgehog (2023.1.1) ou mais recente
- JDK 17 (incluso no Android Studio)
- Dispositivo físico com Android 8.0+ (API 26+) — emulador não cobre bem overlay + accessibility

## Abrir no Android Studio

1. File → Open → selecione esta pasta (`RotaLucro`)
2. Aguarde o Gradle Sync
3. Conecte o dispositivo e rode o app **LucroKm**

## Próximo passo

Após validar que o app abre no Onix, cole o prompt da **Fase 2** (AccessibilityService).
