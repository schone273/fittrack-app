# FitnessTrack App

FitnessTrack je mobilna aplikacija za praćenje treninga, napretka i fizičke forme. Dizajnirana je da bude jednostavna za korišćenje, ali dovoljno moćna da podrži ozbiljan trening.

---

## Features

* Praćenje treninga (po danima i vežbama)
* Evidencija težina, ponavljanja i serija
* Praćenje napretka kroz vreme
* Timer za odmor između serija
* Jednostavan i brz UI za unos podataka
* Podrška za različite tipove treninga (snaga, kardio)

---

## Tech Stack

* Flutter (Dart)
* Material UI
* Lokalna memorija (SQLite / SharedPreferences)

---

## Getting Started

### Prerequisites

* Flutter SDK
* Android Studio ili VS Code
* Emulator ili fizički uređaj

### Installation

```bash
git clone https://github.com/your-username/fitnesstrack.git
cd fitnesstrack
flutter pub get
flutter run
```

---

## Project Structure

```
lib/
│
├── models/        # Podaci (Workout, Exercise, itd.)
├── screens/       # UI ekrani
├── widgets/       # Reusable komponente
├── services/      # Logika (storage, timer, itd.)
└── main.dart      # Entry point aplikacije
```

---

## Future Improvements

* Online sync (Firebase ili backend)
* User authentication
* AI preporuke treninga
* Statistika i grafikoni
* Dark mode

---

## Screenshots

Dodaj ovde slike aplikacije.

---

## Contributing

Pull requestovi su dobrodošli. Za veće izmene, prvo otvori issue.

---

## License

Ovaj projekat je open-source i može se koristiti slobodno.

---

## Author

Nenad Adamovic

---
