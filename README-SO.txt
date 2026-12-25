HARGEISA BUS PAY — OFFLINE PROTOTYPE

Waxa ku jira:
- Bogga hore: Darawal iyo Rakaab
- Foomka xogta darawalka iyo baska
- Dashboard 35 kursi ah
- Xaalad casaan/cagaar
- Aqoonsi QR oo kursi kasta gaar u ah (sawirka QR wuxuu u baahan karaa internet)
- Xogta tijaabada ee dashboard-ka waxaa lagu kaydiyaa browser-ka qalabkaas (localStorage)
- PWA service worker si bogga loo kaydin karo marka hal mar la furo

Sida loo tijaabiyo:
1. Ka fur index.html browser-ka ama ku martigeli HTTPS.
2. Dooro Darawal, geli xogta, fur dashboard-ka.
3. Dooro kursi oo eeg QR-kiisa.
4. Qaybta Rakaab ka eeg tilmaamaha lacag-bixinta.

XADDIDAADAHA MUHIIMKA AH:
- Tani ma aha APK Android la compile-gareeyay.
- Tani ma laha Bluetooth phone-to-phone.
- Tani ma laha QR scanner camera oo dhamaystiran.
- Tani ma laha ZAAD API ama xaqiijin lacag dhab ah.
- Rakaab iyo darawal telefoonno kala duwan ma wada arkaan xogtan; xogtu waxay ku jirtaa browser-ka qalabka hadda.
- Lacagta ZAAD lama xaqiijin karo offline; darawalku waa inuu hubiyaa rasiidka/transaction-ka dhabta ah ka hor xaqiijinta.
- Si loo sameeyo APK dhab ah oo Bluetooth leh waxaa loo baahan yahay Android native app (Kotlin), Bluetooth permissions/pairing, QR scanning, local database, security, iyo tijaabo laba telefoon ah.
