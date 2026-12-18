# Сборка форка для TestFlight

Рабочая ветка `personal-ios` основана на `release-13.5` официального Telegram-iOS. Версии Xcode и Bazel задаются в [`versions.json`](../versions.json). Команда `git submodule update --init --recursive --depth 1 --jobs 4` скачивает закреплённые зависимости.

## Проверка в симуляторе

В GitHub Actions запустите **Fork Simulator Build** на ветке `personal-ios`. Job собирает Quiet Relay для симулятора на Apple Silicon. В этой сборке используются заглушки `api_id` и `api_hash`, поэтому она подходит для проверки запуска и сборки интерфейса до входа в аккаунт. ZIP из артефакта `Telegram-Simulator` содержит `Payload/Telegram.app`.

## Сборка для iPhone

1. Зарегистрируйте приложение в [Telegram API development tools](https://my.telegram.org/apps). Сборка с Bundle ID `com.adntgv.quietrelay` использует название и иконку Quiet Relay. [Условия Telegram API](https://core.telegram.org/api/terms)
2. Зарегистрируйте в Apple Developer явный Bundle ID приложения и App Group `group.<bundle-id>`. Включите Push Notifications для приложения и App Groups для целей, которым они нужны по [`Telegram/BUILD`](../Telegram/BUILD). Создайте App Store provisioning profile для основного приложения и для каждого включённого расширения. По умолчанию это `.Share`, `.NotificationContent`, `.NotificationService`, `.SiriIntents`, `.Widget` и `.BroadcastUpload`. Используйте сертификат Apple Distribution вашей команды.
3. Создайте карточку iOS-приложения в App Store Connect с тем же Bundle ID. [Создание карточки](https://developer.apple.com/help/app-store-connect/create-an-app-record/add-a-new-app/)
4. Сохраните локальный конфиг в `build/testflight.json` на основе [`template_minimal_development_configuration.json`](../build-system/template_minimal_development_configuration.json). Укажите свой Bundle ID, Team ID, `api_id`, `api_hash`, числовой Apple ID карточки и уникальный `app_specific_url_scheme`. Для дистрибуции используйте `"is_internal_build": "false"` и `"is_appstore_build": "true"`. Положите реальные `.mobileprovision` в `build/testflight-signing/profiles/`. Конфиг и профили находятся в игнорируемом Git каталоге `build/`.
5. Соберите IPA командой ниже. `BUILD_NUMBER` должен быть новым для этой версии приложения в App Store Connect.

```bash
python3 build-system/Make/Make.py build \
  --configurationPath=build/testflight.json \
  --codesigningInformationPath=build/testflight-signing \
  --configuration=release_arm64 \
  --buildNumber="$BUILD_NUMBER" \
  --outputBuildArtifactsPath=build/testflight-artifacts
```

Проверьте Bundle ID, подпись основного приложения и профили вложенных расширений. Загрузите `build/testflight-artifacts/Telegram.ipa` через Fastlane `upload_to_testflight` по аналогии с `guidla` и `reding_app`. После обработки сборки заполните сведения об использовании шифрования и добавьте сборку в группу внутренних тестировщиков с вашим Apple Account. [Загрузка сборок](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds/), [шифрование](https://developer.apple.com/help/app-store-connect/test-a-beta-version/provide-export-compliance-information-for-beta-builds/), [внутренние тестировщики](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/)
