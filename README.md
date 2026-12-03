# Portfolio Tracker

**[Polski](#polski) · [English](#english)**

---

## Polski

Portfolio Tracker pokazuje w jednym miejscu wartość Twoich kont: giełd kryptowalut, brokera, portfeli krypto, gotówki i metali.
Wszystkie dane zostają na Twoim komputerze. Aplikacja tylko **odczytuje** salda. Nie może niczego kupić, sprzedać ani wypłacić.

### 1. Pobierz

1. Kliknij **[Releases](../../releases/latest)** (najnowsza wersja).
2. W sekcji **Assets** kliknij plik dla swojego komputera:
   - Mac: **Portfolio-Tracker-macOS.dmg**
   - Windows: **Portfolio-Tracker-Windows-Setup.exe**

### 2. Zainstaluj na Macu

1. Otwórz pobrany plik **Portfolio-Tracker-macOS.dmg** (dwuklik w folderze *Pobrane*).
2. W oknie, które się pojawi, przeciągnij ikonę **Portfolio Tracker** na folder **Applications**.
3. Zamknij to okno. Otwórz folder **Aplikacje** i kliknij dwukrotnie **Portfolio Tracker**.
4. Pojawi się komunikat, że macOS nie może sprawdzić aplikacji. To normalne, bo aplikacja nie pochodzi z App Store. Kliknij **Gotowe** (nie „Przenieś do kosza”).
5. Otwórz **Ustawienia systemowe** → **Prywatność i ochrona**.
6. Przewiń w dół do sekcji **Ochrona**. Zobaczysz napis o zablokowaniu „Portfolio Tracker”. Kliknij **Otwórz mimo to**.
7. Podaj hasło do Maca i kliknij jeszcze raz **Otwórz mimo to**.

Kroki 4–7 robisz tylko przy pierwszym uruchomieniu każdej nowej wersji.

### 2. Zainstaluj na Windowsie

1. Kliknij dwukrotnie pobrany plik **Portfolio-Tracker-Windows-Setup.exe**.
2. Jeśli pojawi się niebieskie okno **„System Windows ochronił ten komputer”**: kliknij **Więcej informacji**, a potem **Uruchom mimo to**. To normalne, bo aplikacja nie ma płatnego certyfikatu Microsoftu.
3. Wybierz język i klikaj **Dalej**, potem **Zainstaluj**, na końcu **Zakończ**.
4. Aplikację znajdziesz w menu **Start** pod nazwą **Portfolio Tracker**.

### 3. Pierwsze uruchomienie

1. Kliknij **Przejdź do ustawień**.
2. Uzupełnij dane tylko tych usług, z których korzystasz. Skąd je wziąć, opisuje punkt 4 poniżej.
3. Kliknij **Zapisz**, potem **Odśwież portfel**.

**Bezpieczeństwo:**
- Klucze API twórz zawsze z uprawnieniem **tylko do odczytu**.
- **Nigdy** nie wpisuj nigdzie 12/24 słów z portfela (seed phrase). Aplikacja ich nie potrzebuje i nigdy o nie nie poprosi.
- Klucze zapisują się w systemowym sejfie (Pęk kluczy na Macu, Menedżer poświadczeń na Windowsie).

### 4. Podłączanie kont

Wszystko wpisujesz w aplikacji w zakładce **Ustawienia**. Każda usługa ma tam swoją kartę. Gdy skończysz, kliknij **Zapisz** na dole.

Strony OKX, Interactive Brokers i Zerion czasem zmieniają wygląd. Jeśli przycisk nazywa się trochę inaczej niż tutaj, szukaj najbliższego odpowiednika.

#### OKX (giełda kryptowalut)

Potrzebujesz trzech rzeczy: **API Key**, **Secret Key** i **Passphrase**.

1. Zaloguj się na OKX w przeglądarce na komputerze.
   - Jeśli logujesz się na **my.okx.com**, Twoje konto jest unijne. Zapamiętaj to, przyda się w kroku 11.
2. Kliknij ikonę profilu w prawym górnym rogu, potem **API**.
3. Kliknij **Utwórz klucz API** (*Create API key*).
4. Jeśli OKX zapyta o przeznaczenie klucza, wybierz **API trading** / handel przez API.
5. **Nazwa klucza:** wpisz np. `portfolio-tracker`.
6. **Passphrase:** wymyśl hasło do tego klucza i zapisz je. To Twoja **Passphrase**. OKX nie pokaże jej drugi raz.
7. **Uprawnienia:** zaznacz tylko **Odczyt** (*Read*). **Nie** zaznaczaj *Handel* ani *Wypłata*.
8. Pole z adresem IP zostaw puste.
9. Kliknij **Potwierdź** i przejdź weryfikację (kod z SMS, e-maila lub aplikacji).
10. Pojawią się **API Key** i **Secret Key**. Skopiuj oba od razu do aplikacji (zakładka **Ustawienia** → karta **OKX**) razem z Passphrase z kroku 6.
11. Jeśli logujesz się na **my.okx.com**, zaznacz w aplikacji **Konto założone w UE (logujesz się na my.okx.com)**. Bez tego OKX odrzuci klucz.

#### Interactive Brokers

Potrzebujesz dwóch rzeczy: **numeru raportu (Flex Query ID)** i **tokenu Flex Web Service**. Aplikacja pobiera z IBKR raport z **poprzedniego dnia roboczego**, więc wartości IBKR nie są „na żywo”.

Część A: raport

1. Zaloguj się na **ibkr.com** (przycisk **Log In** → Portal).
2. Z menu wybierz **Performance & Reports** → **Flex Queries**.
3. W sekcji **Activity Flex Query** kliknij **+** (utwórz).
4. **Query Name:** wpisz np. `portfolio-tracker`.
5. W **Sections** kliknij **Open Positions**:
   - w **Options** zaznacz **Summary**,
   - kliknij **Select All**, żeby zaznaczyć wszystkie pola,
   - kliknij **Save**.
6. Kliknij **Cash Report**:
   - w **Options** niczego nie zaznaczaj,
   - kliknij **Select All**,
   - kliknij **Save**.
7. W **Delivery Configuration** ustaw:
   - **Format:** **XML**
   - **Period:** **Last Business Day**
8. Resztę zostaw bez zmian. W **General Configuration** pole **Date Format** musi mieć wartość `yyyyMMdd` (to ustawienie domyślne). Kliknij **Continue**, potem **Create**.
9. Wrócisz do listy raportów. Kliknij swój raport `portfolio-tracker`: u góry, w **Activity Flex Query Details**, zobaczysz **Query ID**, np. `1234567`. To jest **Flex Query ID**.

Część B: token

1. Na tej samej stronie (**Flex Queries**) znajdź **Flex Web Service Configuration** i kliknij ikonę koła zębatego. Otworzy się strona **Configure Flex Web Service**.
2. Zaznacz pole **Flex Web Service Status**.
3. Kliknij **Generate New Token** (niebieski przycisk na dole) i wybierz ważność tokenu:
   - **rok (zalecane)**: bezpieczniej, bo token sam wygaśnie. Raz w roku trzeba wygenerować nowy i wkleić go w aplikacji;
   - **bez wygasania**: wygodniej, bo IBKR nie zniknie nagle z aplikacji. Jeśli jednak token wycieknie, ktoś może podglądać Twoje pozycje, dopóki nie wygenerujesz nowego (stary wtedy przestaje działać).

   Token pozwala tylko czytać raporty. Nie da się nim handlować ani wypłacać pieniędzy.
4. Skopiuj token.
5. W aplikacji, w zakładce **Ustawienia** → karta **Interactive Brokers**, wpisz:
   - **Token Flex Web Service:** token z kroku 4,
   - **Flex Query ID:** sam numer z części A, krok 9.

Datę wygaśnięcia tokenu rocznego zobaczysz na stronie **Configure Flex Web Service**, w polu **Activation Period**. Gdy token wygaśnie, po odświeżeniu zobaczysz **„Gotowe, ale z ostrzeżeniami”**, a pozycji z IBKR zabraknie. Wtedy wygeneruj nowy token (część B) i wklej go w to samo pole.

#### Portfele krypto (MetaMask, Phantom, Ledger itp.)

Aplikacja potrzebuje tylko **publicznych adresów**, tych samych, które podajesz komuś, żeby wysłał Ci krypto. **Nigdy** nie wpisuj 12/24 słów.

1. W aplikacji, w zakładce **Ustawienia** → karta **Portfele krypto**, kliknij **Dodaj portfel**.
2. **Nazwa portfela:** dowolna, np. `phantom`. Pojawi się w raporcie.
3. W swoim portfelu kliknij **Odbierz** / **Receive**, skopiuj adres i wklej go do właściwego pola:
   - adres zaczynający się od **0x** → **Adres Ethereum / EVM** (jeden adres obejmuje Ethereum, Base, Arbitrum, BSC, Polygon i inne sieci),
   - adres Solany → **Adres Solana**,
   - adres zaczynający się od **bc1** → **Bitcoin** (kilka adresów, każdy w osobnej linii).
4. **Bitcoin na Ledgerze:** zamiast pojedynczych adresów możesz wpisać **xpub**. Wtedy aplikacja znajdzie wszystkie adresy tego konta. W Ledger Live otwórz konto Bitcoin, kliknij ikonę klucza (**Edytuj konto**), potem **Zaawansowane**. Skopiuj wartość przy `xpub`.
5. **Klucz API Zerion** (pole nad portfelami) jest potrzebny, jeśli wpisałeś adres Ethereum/EVM albo Solana. Sam Bitcoin działa bez niego. Jak zdobyć klucz:
   1. Wejdź na **dashboard.zerion.io** i zaloguj się (e-mail, Google lub GitHub).
   2. Na stronie głównej panelu zobaczysz swój klucz API. Skopiuj go.
   3. Wklej go w pole **Klucz API Zerion**.

#### Gotówka

Dla pieniędzy, których aplikacja nie odczyta sama (np. konto w banku, Revolut):

1. Karta **Gotówka** → **Dodaj walutę**.
2. **Waluta:** trzy litery, np. `PLN`. **Kwota:** ile masz.
3. Gdy kwota się zmieni, zmień ją tutaj i kliknij **Zapisz**.

#### Metale fizyczne

1. Karta **Metale fizyczne** → **Dodaj metal**.
2. Wypełnij **Nazwa** (np. `Britannia 1oz`), **Metal**, **Waga 1 szt. (uncje)** i **Liczba sztuk**.
3. Jeśli chcesz, wklej link do produktu w pole **Link do produktu na tavex.pl (opcjonalnie)**. Wtedy aplikacja liczy wartość po cenie skupu Tavex, czyli tyle, ile realnie dostałbyś przy sprzedaży. Bez linku używa ceny giełdowej.

### 5. Aktualizacje

Gdy wyjdzie nowa wersja, aplikacja pokaże u góry pasek **„Dostępna jest nowa wersja”**. Kliknij **Pobierz** i zainstaluj ją tak samo jak za pierwszym razem. Ustawienia i klucze zostaną zachowane.

**Na Macu, po każdej aktualizacji:**

1. Przy pierwszym uruchomieniu nowej wersji pojawi się okno: **„Portfolio Tracker chce użyć poufnych informacji przechowywanych w … w pęku kluczy”**.
2. Wpisz hasło do Maca i kliknij **Zawsze pozwalaj** (nie „Pozwól” i nie „Odmów”).
3. To okno może pojawić się kilka razy, raz na każdy zapisany klucz. Za każdym razem kliknij **Zawsze pozwalaj**.

Jeśli kliknąłeś **Odmów**, aplikacja pokaże ekran **„Brak dostępu do zapisanych kluczy”**. Kliknij tam **Spróbuj ponownie** i wybierz **Zawsze pozwalaj**.

---

## English

Portfolio Tracker shows the value of all your accounts in one place: crypto exchanges, broker, crypto wallets, cash and metals.
All data stays on your computer. The app only **reads** balances. It cannot buy, sell or withdraw anything.

### 1. Download

1. Click **[Releases](../../releases/latest)** (latest version).
2. Under **Assets**, click the file for your computer:
   - Mac: **Portfolio-Tracker-macOS.dmg**
   - Windows: **Portfolio-Tracker-Windows-Setup.exe**

### 2. Install on Mac

1. Open the downloaded **Portfolio-Tracker-macOS.dmg** (double-click it in *Downloads*).
2. In the window that opens, drag the **Portfolio Tracker** icon onto the **Applications** folder.
3. Close that window. Open the **Applications** folder and double-click **Portfolio Tracker**.
4. macOS says it can't verify the app. This is expected, because the app isn't from the App Store. Click **Done** (not "Move to Trash").
5. Open **System Settings** → **Privacy & Security**.
6. Scroll down to **Security**. You'll see a note that "Portfolio Tracker" was blocked. Click **Open Anyway**.
7. Enter your Mac password and click **Open Anyway** once more.

Steps 4–7 are only needed the first time you open each new version.

### 2. Install on Windows

1. Double-click the downloaded **Portfolio-Tracker-Windows-Setup.exe**.
2. If a blue **"Windows protected your PC"** window appears: click **More info**, then **Run anyway**. This is expected, because the app has no paid Microsoft certificate.
3. Pick a language and click **Next**, then **Install**, then **Finish**.
4. You'll find the app in the **Start** menu as **Portfolio Tracker**.

### 3. First run

1. Click **Go to settings**.
2. Fill in only the services you use. Section 4 below explains how to get each value.
3. Click **Save**, then **Refresh portfolio**.

**Safety:**
- Always create API keys with **read-only** permission.
- **Never** type the 12/24 words of your wallet (seed phrase) anywhere. The app doesn't need them and will never ask for them.
- Keys are stored in the system vault (Keychain on Mac, Credential Manager on Windows).

### 4. Connecting your accounts

You enter everything in the app's **Settings** tab, where each service has its own card. When you're done, click **Save** at the bottom.

The OKX, Interactive Brokers and Zerion websites change from time to time. If a button is named slightly differently than here, look for the closest match.

#### OKX (crypto exchange)

You need three things: **API Key**, **Secret Key** and **Passphrase**.

1. Log in to OKX in a browser on your computer.
   - If you log in at **my.okx.com**, your account is an EU one. Remember this for step 11.
2. Click the profile icon in the top-right corner, then **API**.
3. Click **Create API key**.
4. If OKX asks what the key is for, choose **API trading**.
5. **Key name:** type e.g. `portfolio-tracker`.
6. **Passphrase:** make up a password for this key and write it down. This is your **Passphrase**; OKX won't show it again.
7. **Permissions:** tick only **Read**. Do **not** tick *Trade* or *Withdraw*.
8. Leave the IP address field empty.
9. Click **Confirm** and complete the verification (code from SMS, email or authenticator app).
10. You'll see the **API Key** and **Secret Key**. Copy both right away into the app (**Settings** tab → **OKX** card), together with the Passphrase from step 6.
11. If you log in at **my.okx.com**, tick **Account opened in the EU (you log in at my.okx.com)** in the app. Without it, OKX rejects the key.

#### Interactive Brokers

You need two things: a **report number (Flex Query ID)** and a **Flex Web Service token**. The app downloads an IBKR report from the **last business day**, so IBKR values are not live.

Part A: the report

1. Log in at **ibkr.com** (**Log In** button → Portal).
2. In the menu, choose **Performance & Reports** → **Flex Queries**.
3. In the **Activity Flex Query** section, click **+** (create).
4. **Query Name:** type e.g. `portfolio-tracker`.
5. Under **Sections**, click **Open Positions**:
   - under **Options**, tick **Summary**,
   - click **Select All** to tick every field,
   - click **Save**.
6. Click **Cash Report**:
   - under **Options**, leave everything unticked,
   - click **Select All**,
   - click **Save**.
7. Under **Delivery Configuration**, set:
   - **Format:** **XML**
   - **Period:** **Last Business Day**
8. Leave everything else as it is. Under **General Configuration**, **Date Format** must stay `yyyyMMdd` (the default). Click **Continue**, then **Create**.
9. You're back at the list of reports. Click your `portfolio-tracker` report: at the top, under **Activity Flex Query Details**, you'll see **Query ID**, e.g. `1234567`. That is the **Flex Query ID**.

Part B: the token

1. On the same page (**Flex Queries**), find **Flex Web Service Configuration** and click the gear icon. The **Configure Flex Web Service** page opens.
2. Tick **Flex Web Service Status**.
3. Click **Generate New Token** (the blue button at the bottom) and choose how long the token is valid:
   - **one year (recommended)**: safer, because the token expires on its own. Once a year you'll need to generate a new one and paste it into the app;
   - **never expires**: more convenient, because IBKR won't suddenly drop out of the app. But if the token leaks, someone could view your positions until you generate a new one (the old one then stops working).

   The token can only read reports. It can't be used to trade or withdraw money.
4. Copy the token.
5. In the app, in the **Settings** tab → **Interactive Brokers** card, enter:
   - **Flex Web Service token:** the token from step 4,
   - **Flex Query ID:** just the number from part A, step 9.

You'll find a one-year token's expiry date on the **Configure Flex Web Service** page, under **Activation Period**. When it expires, refreshing shows **"Done, with warnings"** and the IBKR positions are missing. Generate a new token (part B) and paste it into the same field.

#### Crypto wallets (MetaMask, Phantom, Ledger etc.)

The app only needs **public addresses**, the same ones you give someone so they can send you crypto. **Never** type your 12/24 words.

1. In the app, in the **Settings** tab → **Crypto wallets** card, click **Add wallet**.
2. **Wallet name:** anything, e.g. `phantom`. It shows up in the report.
3. In your wallet, click **Receive**, copy the address and paste it into the matching field:
   - an address starting with **0x** → **Ethereum / EVM address** (one address covers Ethereum, Base, Arbitrum, BSC, Polygon and other networks),
   - a Solana address → **Solana address**,
   - an address starting with **bc1** → **Bitcoin** (several addresses, one per line).
4. **Bitcoin on a Ledger:** instead of single addresses you can enter the **xpub**, and the app will find every address of that account. In Ledger Live, open the Bitcoin account, click the wrench icon (**Edit account**), then **Advanced**. Copy the value next to `xpub`.
5. The **Zerion API key** (the field above the wallets) is needed if you entered an Ethereum/EVM or Solana address. Bitcoin alone works without it. To get the key:
   1. Go to **dashboard.zerion.io** and sign in (email, Google or GitHub).
   2. Your API key is shown on the dashboard's main page. Copy it.
   3. Paste it into the **Zerion API key** field.

#### Cash

For money the app can't read by itself (e.g. a bank account, Revolut):

1. **Cash** card → **Add currency**.
2. **Currency:** three letters, e.g. `PLN`. **Amount:** how much you have.
3. When the amount changes, update it here and click **Save**.

#### Physical metals

1. **Physical metals** card → **Add metal**.
2. Fill in **Name** (e.g. `Britannia 1oz`), **Metal**, **Weight per piece (oz)** and **Number of pieces**.
3. Optionally paste the product link into **Product link on tavex.pl (optional)**. The app then values it at Tavex's buyback price, i.e. what you'd actually get when selling. Without a link it uses the exchange price.

### 5. Updates

When a new version is out, the app shows a **"Version … is available"** bar at the top. Click **Download** and install it the same way as the first time. Your settings and keys are kept.

**On a Mac, after every update:**

1. The first time you open the new version, a window appears: **"Portfolio Tracker wants to use your confidential information stored in … in your keychain"**.
2. Enter your Mac password and click **Always Allow** (not "Allow" and not "Deny").
3. This window may appear several times, once per saved key. Click **Always Allow** each time.

If you clicked **Deny**, the app shows a **"No access to your saved keys"** screen. Click **Try again** there and choose **Always Allow**.
