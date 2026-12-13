KAĶA BARĪBAS KALKULATORS — ANDROID PROJEKTS

Kas tas ir?
Šis ir vienkāršs Android Studio projekts. Lietotnes ekrāns ir veidots HTML/CSS/JavaScript,
bet Android daļa to atver WebView logā. Tas ļauj redzēt, kā tīmekļa prototips kļūst par APK.

Kā izveidot APK:
1. Datorā instalē Android Studio (https://developer.android.com/studio).
2. Atarhivē CatFoodCalculator.zip.
3. Android Studio izvēlies File > Open un atver mapi CatFoodCalculator.
4. Sagaidi, līdz Gradle sinhronizācija pabeidzas. Ja Android Studio piedāvā instalēt
   trūkstošo Android SDK platformu, apstiprini.
5. Izvēlnē Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Kad būvēšana pabeigta, nospied saiti 'locate' paziņojumā.
   APK parasti būs: app/build/outputs/apk/debug/app-debug.apk
7. Pārsūti APK uz telefonu un atver to. Android var prasīt atļaut instalēšanu no šī avota.

Prasības:
- Android Studio ar Android SDK Platform 35 (vai Android Studio piedāvāto saderīgo SDK).
- JDK, ko nodrošina Android Studio (parasti nav atsevišķi jāinstalē).
- Interneta pieslēgums pirmajai Gradle atkarību lejupielādei.

Piezīme:
Šis ir mācību prototips, nevis veterinārs uztura rīks. Koeficienti ir aptuveni.
Reālo barības devu pielāgo kaķa ķermeņa kondīcijai, svara dinamikai un veterinārārsta ieteikumiem.

Projekts ir apzināti vienkāršs: vari atvērt app/src/main/assets/index.html un mainīt tekstus,
krāsas un aprēķinu JavaScript kodu.
