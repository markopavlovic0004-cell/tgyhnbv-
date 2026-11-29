# Civil Engineer Pro 1.1

Android aplikacija za građevinske profesionalce i korisnike koji samostalno grade ili renoviraju. Interfejs je na srpskom jeziku, ćirilicom, a početno tržište je Srbija.

## Funkcije u ovoj razvojnoj verziji
- Početni ekran sa glavnim sekcijama.
- Kalkulator zidanja: neto površina, broj blokova prema unetim dimenzijama i rezerva, orijentaciona količina maltera.
- Kalkulator krečenja: površina zidova, broj slojeva, pokrivnost i rezerva boje.
- Kalkulator betona: geometrijска запремина елемента и резерва.
- Калкулатор запремине и процене масе.
- Каталог материјала са претрагом и категоријама.
- Привремено чување прорачуна током трајања сесије.
- Основни приказ секција за пројекте и продавнице; 2D цртање и мапа још нису имплементирани.

## Build APK без локалног рачунара
Пројекат садржи GitHub Actions workflow у `.github/workflows/build-apk.yml`. Отпремите садржај овог пројекта у GitHub репозиторијум. У картици Actions покрените **Build Android APK**. Када се workflow успешно заврши, преузмите artifact `CivilEngineerPro-1.1-debug`.

## Технички подаци
- Kotlin, Jetpack Compose, Material 3
- Android minSdk 24, compileSdk 35
- Gradle 8.9, Android Gradle Plugin 8.7.3, Kotlin 2.0.21
- Верзија апликације: 1.1 (versionCode 2)

## Важно
Калкулатори дају информативне количинске процене. Потрошња материјала зависи од производа, начина уградње и услова на градилишту. Ови алати не замењују пројектантски/статички прорачун, важеће стандарде или стручну проверу. Сачувани прорачуни се у овој верзији чувају само док је апликација отворена; трајна локална база биће додата у следећем кораку.
