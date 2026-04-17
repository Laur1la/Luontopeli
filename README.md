# Luontopeli 🌿

Luontopeli on Android-sovellus, jossa käyttäjä lähtee luontoretkelle ja kirjaa havaintojaan, kuten kasveja, eläimiä ja muita luontokohteita. Sovellus hyödyntää puhelimen sensoreita ja koneoppimista tarjotakseen interaktiivisen luontokokemuksen.

## Ominaisuudet

* 📍 GPS-reitin tallennus ja karttanäkymä (OpenStreetMap)
* 👣 Askelmittaus ja kuljetun matkan seuranta
* 📷 Kuvien ottaminen CameraX:llä
* 🌱 Luontokohteiden tunnistus ML Kitin avulla
* 🗺️ Luontohavaintojen tallennus ja näyttö kartalla

## Arkkitehtuuri

* MVVM (Model–View–ViewModel)
* Offline-first -periaate
* Room-tietokanta datan tallennukseen

## Teknologiat

* Kotlin + Jetpack Compose
* Material Design 3
* Navigation Compose
* CameraX
* ML Kit (Image Labeling)
* osmdroid (OpenStreetMap)
* Android Sensor API (askelmittari, gyroskooppi)
* LocationManager (GPS)

## Projektin sisältö

Sovellus on rakennettu vaiheittain:

1. Perusrakenne (teema, navigaatio, MVVM)
2. Sensorit (askelmittaus, liike)
3. GPS ja kartat
4. Kamera ja kuvien tallennus
5. ML-pohjainen tunnistus
