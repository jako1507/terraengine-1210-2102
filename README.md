# TERRA Engine v1.1

Android (arm64-v8a) uchun 100% C++20 / OpenGL ES 3.2 dvigatel. Java/Kotlin yo'q:
faqat `android.app.NativeActivity` + `android_native_app_glue`.

## Qurish
GitHub: repoga push qiling -> Actions -> "TERRA Engine APK" -> artifact `TERRA-Engine-arm64-v8a`.
Lokal: JDK 17 + Android SDK/NDK 27.2.12479018 + Gradle 8.9

    gradle assembleRelease --no-daemon --stacktrace
    adb install -r app/build/outputs/apk/release/app-release.apk
    adb logcat -s TERRA

## v1.1 tuzatishlari
- `android-actions/setup-android` olib tashlandi. Google 2026-09 da eskirgan `tools`
  SDK paketini tarqatishni to'xtatdi, action esa uni default so'rardi:
  "Failed to find package 'tools'" -> "sdkmanager failed with exit code 1".
  Endi runner'dagi sdkmanager to'g'ridan-to'g'ri chaqiriladi.
- Build logi `build.log` ga yoziladi, xatolar GitHub Annotations'da chiqadi
  (productionresultssa*.blob.core.windows.net DNS bloklanganda ham o'qiladi).
- TextureLoader.cpp: `<cstdlib>` qo'shildi (std::abs(int)).

## Modullar
core/    Logger, LinearAllocator, JobSystem (barcha yadrolar)
math/    NEON Vec3/Vec4/Mat3/Mat4/Quat
ecs/     sparse-set Data-Oriented ECS
physics/ AABB/Sphere/OBB, RigidBody, Raycast, parallel PhysicsWorld
assets/  PNG(ichki inflate)/TGA, glTF 2.0/GLB/OBJ, tangent, kesh
renderer/PBR(GGX), ShadowMap+PCF, HDR+Bloom+ACES+Gamma+FXAA
platform/EGL, multi-touch, akselerometr/giroskop, DeltaTime/FPS

## Boshqaruv
1 barmoq surish = kamera orbitasi; 2 barmoq = zoom; qisqa tegish = raycast impuls.

## Cheklovlar (halol)
Bitta soya kaskadi, box-box manifold approksimatsiyasi, kontakt yechimi ketma-ket
(generatsiya parallel), IBL/SSR/TAA yo'q, PNG 8-bit non-interlaced.
Bu ixcham, ishlaydigan poydevor - Unreal/Frostbite darajasi emas.
