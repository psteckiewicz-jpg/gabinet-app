# BalanceHEM - Gabinet Hematologiczny

Aplikacja do rejestracji wizyt w gabinecie hematologicznym.

## Wdrożenie na Vercel przez GitHub

### Krok 1: Stwórz repozytorium na GitHub

1. Wejdź na [github.com](https://github.com) i zaloguj się
2. Kliknij **"New repository"** (zielony przycisk)
3. Nazwij repozytorium, np. `gabinet-app`
4. Ustaw jako **Private** (prywatne) lub **Public**
5. **NIE** zaznaczaj "Add README" ani innych opcji
6. Kliknij **"Create repository"**

### Krok 2: Wgraj pliki do GitHub

Rozpakuj pobrany ZIP i w terminalu (lub Git Bash na Windows):

```bash
cd gabinet-app
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/TWOJ_USERNAME/gabinet-app.git
git push -u origin main
```

### Krok 3: Połącz z Vercel

1. Wejdź na [vercel.com](https://vercel.com) i zaloguj się przez GitHub
2. Kliknij **"Add New..."** → **"Project"**
3. Znajdź i wybierz swoje repozytorium `gabinet-app`
4. Vercel automatycznie wykryje Vite - ustawienia zostaw domyślne
5. Kliknij **"Deploy"**

**Gotowe!** Po chwili aplikacja będzie dostępna pod adresem typu:
`https://gabinet-app.vercel.app`

## Lokalne uruchomienie (opcjonalne)

```bash
npm install
npm run dev
```

Aplikacja będzie dostępna pod `http://localhost:5173`

## Aktualizacje

Po każdej zmianie w kodzie wystarczy:

```bash
git add .
git commit -m "Opis zmian"
git push
```

Vercel automatycznie wdroży nową wersję.
