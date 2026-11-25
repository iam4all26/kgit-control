# kgit-control: workflows/flutter.yml v10

Upload workflows/flutter.yml to the kgit-control repository (replace the existing file). No app release needed.
Change from v9: new optional `apk_abi` input (universal, arm64-v8a, armeabi-v7a, x86_64) so the APK can be built only for one phone type. Default "universal" behaves exactly like v9.
Keeps the placeholders (__ORG__.__NAME__, __PERMISSION_DEPS__) that the app fills in. Not run on GitHub yet: test one build after uploading.
