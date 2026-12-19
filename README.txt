SHAXMAT 3D - Android loyiha

1) Android Studio (Koala yoki yangiroq) ni oching: File > Open > shu papkani tanlang.
2) Gradle sync tugashini kuting (SDK va Gradle ni oziyam yuklaydi, internet kerak).
3) Build > Build Bundle(s) / APK(s) > Build APK(s).
4) APK: app/build/outputs/apk/debug/app-debug.apk  (telefoniga ornatsa boladi)

Oyin fayllari: app/src/main/assets/index.html  (+ three.min.js, internetsiz ishlaydi)
Ilova nomi: app/src/main/res/values/strings.xml

ANDROID STUDIOSIZ (GitHub orqali):
1) github.com da bepul akkaunt oching, yangi repository yarating.
2) Shu papka ichidagi hamma narsani repoga yuklang (.github papkasi ham kerak).
3) Repo > Actions bolimida "Build APK" ishlaydi (3-5 daqiqa).
4) Tugagach ichiga kirib "Shaxmat3D-apk" artifactini yuklab oling > zip ichida app-debug.apk.
