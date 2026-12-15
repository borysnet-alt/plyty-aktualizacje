# BOGMAT – Rozkrój płyt – aktualizacje

Pliki aktualizacji programu **BOGMAT – Rozkrój płyt warstwowych** dla Windows.

Program (od wersji 1.1.3) sam sprawdza ten adres i proponuje aktualizację (Pomoc → „Sprawdź aktualizacje…”).
Nie trzeba niczego pobierać ręcznie.

- `aktualizacja.json` – informacja o najnowszej wersji (wersja, adres łatki, SHA-256, lista zmian),
- `aktualizacja.json.sig` – podpis Ed25519 tego pliku; program instaluje łatkę tylko przy poprawnym podpisie i zgodnej sumie SHA-256,
- `latki/` – łatki (instalują się w tle i uruchamiają program ponownie; projekty i ustawienia zostają).
