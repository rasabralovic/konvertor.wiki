Novo različico izda **samo vzdrževalec**, in sicer **po združitvi** sprememb v vejo `main`.

## Semantično označevanje različic

Projekt uporablja obliko `MAJOR.MINOR.PATCH`:

| Vrsta spremembe | Primer | Različica |
|---|---|---|
| **PATCH** – popravek napake | prevod sporočila o neznani možnosti | `v1.0.0 → v1.0.1` |
| **MINOR** – nova funkcionalnost | nova pretvorba hitrosti | `v1.0.1 → v1.1.0` |
| **MAJOR** – nezdružljiva sprememba | sprememba vrstnega reda možnosti v meniju | `v1.1.0 → v2.0.0` |

Naslednja nova pretvorba bo torej izdana kot `v1.2.0`.

## Ustvarjanje oznake (tag)

```bash
git switch main
git pull
git tag -a vX.Y.Z -m "Različica X.Y.Z: kratek opis"
git push origin vX.Y.Z
```

Oznaka je **anotirana** (`-a`) in samodejno **podpisana z GPG** (nastavitev `tag.gpgsign`).

## Izdaja na GitHubu

1. **Releases → Draft a new release**
2. Izberite pravkar potisnjeno oznako
3. Kliknite **Generate release notes**, ki samodejno navede vse združene pull requeste
4. **Publish release**