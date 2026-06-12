# Geo Auto Call 📍📞

Android aplikacija, kuri automatiškai skambina iš jūsų numerio į tam tikrą numerį, kai jūs artėjate prie nustatytos geografinės lokacijos.

## 🎯 Funkcijos

- ✅ **Geofencing sistema** - stebėjimas nuo 200 metrų spindulio
- ✅ **Laiko ribojimas** - skambučiai tik nuo 16:30 iki 00:00
- ✅ **Automatiniai skambučiai** - kai įžengiate į zoną
- ✅ **GPS monitoringas** - nuolatinis lokacijos stebėjimas
- ✅ **Teisių valdymas** - visos reikalingos Android teisės

## 📍 Nustatymai

**Lokacija:** 54.790142, 25.189510 (Vilnius)  
**Spindulys:** 200 metrų  
**Laikas:** 16:30 - 00:00  
**Telefono numeris:** Pakeiskite `37012345678` į tikslų numerį

## 📋 Reikalavimai

- Android 8.0+ (API 26)
- Google Play Services
- Suteiktos teisės: 
  - ACCESS_FINE_LOCATION
  - ACCESS_COARSE_LOCATION
  - ACCESS_BACKGROUND_LOCATION (Android 10+)
  - CALL_PHONE
  - POST_NOTIFICATIONS (Android 13+)

## 🚀 Pradžia

1. **Parsisiųskite Android Studio** - https://developer.android.com/studio
2. **Klonuokite projektą**
   ```bash
   git clone https://github.com/vitalijzalescevskij-Lirema/geo-auto-call.git
   ```
3. **Atverkite projektą** Android Studio
4. **Pakeiskite telefono numerį** - `app/src/main/kotlin/com/example/geoautocall/receiver/GeofenceBroadcastReceiver.kt`
   ```kotlin
   private const val PHONE_NUMBER = "JŪSŲ_NUMERIS" // Jūsų numeris
   ```
5. **Sukompilikuokite ir paleidžite** - Run > Run 'app'

## 🔧 Pagrindiniai failai

```
app/src/main/kotlin/com/example/geoautocall/
├── MainActivity.kt              - Pagrindinė UI
├── service/
│   └── GeofenceManager.kt       - Geofence valdymas
├── receiver/
│   └── GeofenceBroadcastReceiver.kt  - Geofence įvykiai
└── utils/
    └── TimeUtil.kt              - Laiko patikra (16:30-00:00)
```

## ⚙️ Konfiguracija

### Keisti lokaciją
Redaguokite `GeofenceManager.kt`:
```kotlin
private const val GEOFENCE_LATITUDE = 54.790142
private const val GEOFENCE_LONGITUDE = 25.189510
private const val GEOFENCE_RADIUS_METERS = 200f
```

### Keisti laiką
Redaguokite `TimeUtil.kt`:
```kotlin
private val START_TIME = LocalTime.of(16, 30)  // Pradžia
private val END_TIME = LocalTime.of(0, 0)      // Pabaiga
```

### Keisti telefono numerį
Redaguokite `GeofenceBroadcastReceiver.kt`:
```kotlin
private const val PHONE_NUMBER = "37012345678"
```

## 📝 Žurnalas (Logs)

Norėdami matyti detalias žurnalo informacijas:
```bash
adb logcat | grep -E "GeofenceManager|GeofenceBroadcastReceiver|TimeUtil"
```

## 🐛 Dažnos problemos

**Q: Skambučiai neveikia?**
- Patikrinkite, ar suteiktos visos teisės
- Patikrinkite, ar įjungtas GPS
- Patikrinkite, ar laikas atitinka ribas (16:30-00:00)

**Q: Geofencing neaktualiai?**
- Patikrinkite Google Play Services versiją
- Perkraukite aplikaciją
- Patikrinkite, ar tinklas aktyvus

## 📞 Palaikymas

Jei turite klausimų arba problemų, sukurkite Issue GitHub repository.

## 📄 Licencija

MIT License

---

**Susiufti su geolokacija ir automatiniais skambučiais!** 🚀
