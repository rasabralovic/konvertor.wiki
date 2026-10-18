Postopek je prikazan na primeru pretvorbe hitrosti **km/h ↔ mph**.

## 1. Nova veja

Vejo vedno ustvarite iz posodobljene veje `main`:

```bash
git switch main
git pull
git switch -c feature/ime-pretvorbe
```

## 2. Deklaracija v `src/konverzije.h`

```cpp
// Hitrost
double kmh_v_mph(double kmh);
double mph_v_kmh(double mph);
```

## 3. Implementacija v `src/konverzije.cpp`

Pretvorbeni faktor zapišite kot konstanto, ne kot številko neposredno v kodi:

```cpp
constexpr double KM_NA_MILJO = 1.609344;

double kmh_v_mph(double kmh) {
    return kmh / KM_NA_MILJO;
}

double mph_v_kmh(double mph) {
    return mph * KM_NA_MILJO;
}
```

> **OPOMBA:** Vrednosti, ki se spreminjajo (npr. tečaji valut), se **ne smejo** zapisati neposredno v kodo, ampak se pridobijo prek API-ja. API ključ shranite v datoteko `config.ini`, ki je v `.gitignore` in se ne shrani v repozitorij. Predloga je v `config.example.ini`, v README.md.

## 4. Nova možnost v meniju (`src/main.cpp`)

Uporabite naslednji prosti številki v meniju, npr.:

```cpp
std::cout << "9) Km/h -> mph\n";
std::cout << "10) Mph -> km/h\n";
```

in v `switch`:

```cpp
case 9:  std::cout << vrednost << " km/h = " << kmh_v_mph(vrednost) << " mph\n"; break;
case 10: std::cout << vrednost << " mph = " << mph_v_kmh(vrednost) << " km/h\n"; break;
```

## 5. Test v `tests/test_konverzije.cpp`

Za vsako novo pretvorbo dodajte test:

```cpp
TEST_CASE("Hitrost") {
    CHECK(mph_v_kmh(1) == doctest::Approx(1.609344));
    CHECK(kmh_v_mph(100) == doctest::Approx(62.137119).epsilon(0.0001));
}
```

in ga lokalno zaženite:

```bash
make test
```

## 6. README

Novo pretvorbo dodajte v seznam podprtih pretvorb v `README.md`.

## 7. Commit in pull request

Commit sporočila pišite po pravilih *Conventional Commits* (glej README), npr.:

```bash
git commit -m "feat: dodaj pretvorbo hitrosti (km/h ↔ mph)"
git commit -m "test: dodaj teste za pretvorbo hitrosti"
git push -u origin feature/ime-pretvorbe
```

Nato na GitHubu odprite **pull request** proti veji `main`.

## 8. Preverjanje in pregled kode

- Ob odprtju PR se samodejno zažene **CI** (`gradnja-in-testi`), ki prevede program in zažene teste. Združitev je mogoča **samo, če CI uspe**.
- Sledi **pregled kode** (code review) enega od glavnih sodelavcev. Vsi komentarji morajo biti razrešeni (*Resolved*), preden je združitev mogoča.
- Neposreden `push` na vejo `main` ni mogoč, ker je veja zaščitena.