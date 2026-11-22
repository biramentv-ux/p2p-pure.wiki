<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔐 P2P Secure Messenger · P2P Защитен месинджър</h1>
<blockquote>
<p><strong>Без акаунт. Без телефонен номер. Без сървър, който пази разговорите ти.</strong>
<strong>No account. No phone number. No server that keeps your conversations.</strong></p>
</blockquote>
<p><a href="https://claude.ai/chat/36614b97-7c96-4396-8270-01587c90db13#-%D0%B1%D1%8A%D0%BB%D0%B3%D0%B0%D1%80%D1%81%D0%BA%D0%B8">🇧🇬 Български</a> · <a href="https://claude.ai/chat/36614b97-7c96-4396-8270-01587c90db13#-english">🇬🇧 English</a> · <a href="https://dyrakarmy.online/">🌐 Сайт / Site</a> · <a href="https://dyrakarmy.online/app/">▶️ Онлайн версия / Web app</a> · <a href="https://github.com/biramentv-ux/p2p-pure-releases/releases">⬇️ Сваляне / Downloads</a></p>
<hr>
<p>&lt;a id="-български"&gt;&lt;/a&gt;</p>
<h1>🇧🇬 Български</h1>
<h2>🎯 Защо съществува това?</h2>
<p>Повечето месинджъри ти искат телефонен номер, пазят „метаданните“ ти в чужд облак и ти казват „довери ни се“. Тук е обратното: <strong>съобщенията се шифроват на твоето устройство и отиват директно при събеседника</strong>, през WebRTC. Няма централна база с акаунти, няма проверка по SMS или имейл, няма облак, който може да бъде хакнат, купен или принуден да предаде данни.</p>
<p>Профилът ти е ключ, който се пази само на устройството. Губиш ли го, връщаш го с <strong>12 думи</strong> (BIP39). Това е всичко.</p>
<h2>⚡ Опитай за 60 секунди</h2>
<ol>
<li>Отвори <strong><a href="https://dyrakarmy.online/app/">dyrakarmy.online/app</a></strong> в браузъра на телефона или компютъра. Нищо за инсталиране.</li>
<li>Натисни „Създай профил“ (passkey или парола) и <strong>запиши 12-те думи на хартия</strong>.</li>
<li>Покажи своя QR на човек до теб. Той го сканира и ти сканираш неговия.</li>
<li>И двамата виждате <strong>12 думи за проверка</strong>. Ако са еднакви, никой не стои по средата. Натиснете „Думите съвпадат“.</li>
<li>Пишете, пращайте снимки и файлове, звънете. Всичко е директно между вас.</li>
</ol>
<blockquote>
<p>💡 Първото сдвояване е най-добре да е в една Wi‑Fi мрежа. Някои мобилни мрежи блокират директните връзки (виж „Честно за ограниченията“).</p>
</blockquote>
<h2>✨ Какво можеш да правиш</h2>

  | Функция | Накратко
-- | -- | --
🪪 | Профил без регистрация | Passkey или парола → идентичност did:key. Без имейл и SMS.
🔑 | Възстановяване | 12 думи, записани веднъж.
💬 | Шифровани чатове | Double Ratchet; историята е в IndexedDB, шифрована с AES-GCM.
🔢 | 12 думи за проверка | Изчисляват се от публичните ключове на двамата (132 бита). Съвпаднат ли, връзката е чиста.
📎 | Файлове до 100 MB | Директно; прекъснат файл продължава от същото място.
📞 | Аудио и видео | DTLS‑SRTP, споделяне на екрана, смяна на камерата, преместване при смяна на мрежата.
👥 | Групи до 9 души | Админ, име, снимка; новият член не вижда старата история.
⏱️ | Изчезващи съобщения | 5 минути, 1 час, 1 ден или 1 седмица, за всички в чата.
🔒 | Заключване и бутон за паника | „Изтрий всичко от това устройство“ работи и от заключен екран.
📲 | Нов телефон | Местиш профила и контактите със QR, шифровано, без сървър.
🌍 | 6 езика | BG, EN, RU, DE, ES, PT. Сайтът е на 8.
🖥️ | Навсякъде | Уеб/PWA, Windows, Linux, Android (подписан APK), разширение за Chrome.


<p>Tor against the real network is verified in CI (bootstrap ~4 s, onion link ~11 s). It has not yet been tried on real phones.</p>
<h2>⚠️ Honest limitations</h2>
<p>We don't sell "unhackable". Here is what you should know:</p>
<ul>
<li><strong>The cryptography has not been audited by an independent team.</strong> The Double Ratchet is our own implementation of Signal's public specification, not the official <code>libsignal</code>. CPace (PAKE) matches the test vectors but is not audited either.</li>
<li><strong>No TURN relay by default.</strong> Strict NATs and corporate firewalls may block the link. You can add <strong>your own</strong> TURN server.</li>
<li><strong>One server with a narrow role:</strong> a Cloudflare Worker for the short invites. It sees no messages, but the Cloudflare platform sees IP addresses, like any host.</li>
<li><strong>Deleting a chat</strong> reaches the other side only if they are online.</li>
<li><strong>The native Android and Windows parts, the mesh radio and the background link</strong> haven't been tried on real devices yet.</li>
<li><strong>Without the 12 words you cannot recover the identity.</strong> There is no "forgot password": nobody exists who could reset it.</li>
</ul>
<p>Threat model: <a href="https://github.com/biramentv-ux/p2p-pure/blob/main/docs/THREAT_MODEL.md">THREAT_MODEL.md</a> · Protocol: <a href="https://github.com/biramentv-ux/p2p-pure/blob/main/docs/PROTOCOL.md">PROTOCOL.md</a> · Security: <a href="https://github.com/biramentv-ux/p2p-pure/blob/main/SECURITY.md">SECURITY.md</a></p>
<h2>❓ FAQ</h2>
<p><strong>Do I need an account or a phone number?</strong> No. Your identity is a key on your device.</p>
<p><strong>What if I lose my phone?</strong> New phone + the 12 words = the same identity. Chats don't come back (no cloud); contacts return only if you moved them earlier.</p>
<p><strong>Can anyone read my messages?</strong> Not on the way: they are end-to-end encrypted. But an unlocked phone in the wrong hands shows everything. That's why there is auto-lock and a panic button.</p>
<p><strong>Why won't it connect?</strong> Try the same Wi‑Fi for the first pairing, or use your own TURN.</p>
<p><strong>Can strangers message me?</strong> No. A link exists only after an invite exchange; notifications come only from people you know.</p>
<p><strong>Is it free? Is the code open?</strong> Yes and yes. Code: <a href="https://github.com/biramentv-ux/p2p-pure">p2p-pure</a>. Releases: <a href="https://github.com/biramentv-ux/p2p-pure-releases">p2p-pure-releases</a>.</p>
<h2>🧰 For developers</h2>
<pre><code class="language-bash">git clone https://github.com/biramentv-ux/p2p-pure.git
cd p2p-pure
npm ci
npm run dev        # http://localhost:5173
</code></pre>
<ul>
<li>Stack: React + TypeScript + Vite, WebRTC Data Channel, WebCrypto, IndexedDB, PWA, Capacitor, Tauri, Electron.</li>
<li>1200+ unit tests (Vitest), browser e2e (Playwright), fuzzing (fast-check), NAT lab.</li>
<li>Needs Node.js 22.12+ and Git. Full guide: <a href="https://github.com/biramentv-ux/p2p-pure#readme">README</a>.</li>
</ul>
<h2>🗺️ Where we are going</h2>
<ul>
<li>An independent audit of the cryptography.</li>
<li>A real two-phone test: the Tor APK and the background link.</li>
<li>A mesh screen (send and show in the chat).</li>
<li>F-Droid publication; iOS through TestFlight.</li>
</ul>
<h2>🤝 How to help</h2>
<p>Try it on real devices and open an <a href="https://github.com/biramentv-ux/p2p-pure/issues">issue</a>: which network failed, on which phone, what you saw. Report vulnerabilities privately (see <a href="https://github.com/biramentv-ux/p2p-pure/blob/main/SECURITY.md">SECURITY.md</a>), not in a public issue.</p></body></html><!--EndFragment-->
</body>
</html># 🔐 P2P Secure Messenger · P2P Защитен месинджър

> **Без акаунт. Без телефонен номер. Без сървър, който пази разговорите ти.**
> **No account. No phone number. No server that keeps your conversations.**

[[🇧🇬 Български](https://claude.ai/chat/36614b97-7c96-4396-8270-01587c90db13#-%D0%B1%D1%8A%D0%BB%D0%B3%D0%B0%D1%80%D1%81%D0%BA%D0%B8)](#-български) · [[🇬🇧 English](https://claude.ai/chat/36614b97-7c96-4396-8270-01587c90db13#-english)](#-english) · [[🌐 Сайт / Site](https://dyrakarmy.online/)](https://dyrakarmy.online/) · [[▶️ Онлайн версия / Web app](https://dyrakarmy.online/app/)](https://dyrakarmy.online/app/) · [[⬇️ Сваляне / Downloads](https://github.com/biramentv-ux/p2p-pure-releases/releases)](https://github.com/biramentv-ux/p2p-pure-releases/releases)

---

<a id="-български"></a>

# 🇧🇬 Български

## 🎯 Защо съществува това?

Повечето месинджъри ти искат телефонен номер, пазят „метаданните“ ти в чужд облак и ти казват „довери ни се“. Тук е обратното: **съобщенията се шифроват на твоето устройство и отиват директно при събеседника**, през WebRTC. Няма централна база с акаунти, няма проверка по SMS или имейл, няма облак, който може да бъде хакнат, купен или принуден да предаде данни.

Профилът ти е ключ, който се пази само на устройството. Губиш ли го, връщаш го с **12 думи** (BIP39). Това е всичко.

## ⚡ Опитай за 60 секунди

1. Отвори **[[dyrakarmy.online/app](https://dyrakarmy.online/app/)](https://dyrakarmy.online/app/)** в браузъра на телефона или компютъра. Нищо за инсталиране.
2. Натисни „Създай профил“ (passkey или парола) и **запиши 12-те думи на хартия**.
3. Покажи своя QR на човек до теб. Той го сканира и ти сканираш неговия.
4. И двамата виждате **12 думи за проверка**. Ако са еднакви, никой не стои по средата. Натиснете „Думите съвпадат“.
5. Пишете, пращайте снимки и файлове, звънете. Всичко е директно между вас.

> 💡 Първото сдвояване е най-добре да е в една Wi‑Fi мрежа. Някои мобилни мрежи блокират директните връзки (виж „Честно за ограниченията“).

## ✨ Какво можеш да правиш

| | Функция | Накратко |
|---|---|---|
| 🪪 | Профил без регистрация | Passkey или парола → идентичност `did:key`. Без имейл и SMS. |
| 🔑 | Възстановяване | 12 думи, записани веднъж. |
| 💬 | Шифровани чатове | Double Ratchet; историята е в IndexedDB, шифрована с AES-GCM. |
| 🔢 | 12 думи за проверка | Изчисляват се от публичните ключове на двамата (132 бита). Съвпаднат ли, връзката е чиста. |
| 📎 | Файлове до 100 MB | Директно; прекъснат файл продължава от същото място. |
| 📞 | Аудио и видео | DTLS‑SRTP, споделяне на екрана, смяна на камерата, преместване при смяна на мрежата. |
| 👥 | Групи до 9 души | Админ, име, снимка; новият член не вижда старата история. |
| ⏱️ | Изчезващи съобщения | 5 минути, 1 час, 1 ден или 1 седмица, за всички в чата. |
| 🔒 | Заключване и бутон за паника | „Изтрий всичко от това устройство“ работи и от заключен екран. |
| 📲 | Нов телефон | Местиш профила и контактите със QR, шифровано, без сървър. |
| 🌍 | 6 езика | BG, EN, RU, DE, ES, PT. Сайтът е на 8. |
| 🖥️ | Навсякъде | Уеб/PWA, Windows, Linux, Android (подписан APK), разширение за Chrome. |

## 🔗 Седем начина да се запознаете

| # | Начин | Къде сте | Сървър? |
|---|---|---|---|
| 1 | **QR лице в лице** | Заедно | Не |
| 2 | **Кратък код** (5 знака + 3 думи, PAKE) | Отдалеч | Вижда само номера на стаята и шифрован текст |
| 3 | **Bluetooth** | Заедно, в приложението | Не |
| 4 | **QR + звук** | Заедно | Не |
| 5 | **QR + светлина** | Заедно, с камера | Не |
| 6 | **Общ приятел** | Отдалеч | Не (минава по вече шифровани връзки) |
| 7 | **Telegram бот / копирана покана** | Отдалеч | Telegram вижда поканата |

След **всеки** начин сравнявате 12-те думи по друг канал. Това е основната ви защита.
Подробности: [[docs/CONNECTING.md](https://github.com/biramentv-ux/p2p-pure/blob/main/docs/CONNECTING.md)](https://github.com/biramentv-ux/p2p-pure/blob/main/docs/CONNECTING.md)

## 🧭 Как работи, без жаргон

```mermaid
flowchart LR
  A["📱 Ти"] -- "WebRTC · шифровано от край до край" --> B["📱 Събеседникът"]
  A -. "подписана покана, 10 мин." .-> W[("Сигнален Worker")]
  W -. "само препраща" .-> B
```

- **Сигнализация** е само „запознаването“: две устройства си разменят по една подписана покана. След това разговорът върви директно.
- **Шифроването** е Double Ratchet: всяко съобщение има нов ключ. Откраднат ключ не разчита минали, а и бъдещи съобщения се затварят отново.
- **На устройството** всичко (история, контакти, файлове) е шифровано; ключовете живеят само в паметта след отключване.
- **Локалният QR режим не прави мрежови заявки за сигнализация изобщо.**

## 🧪 Експерименти (изключени по подразбиране)

| Код | Идея | Къде |
|---|---|---|
| П3 | Известия без push сървър: Android foreground service държи връзките при изключен екран | Android |
| П4 | Собствен UDP транспорт, когато WebRTC не успее (строги NAT) | Electron, Tauri, Android |
| П5 | Mesh през Bluetooth, Wi‑Fi Aware и LoRa | Ядро + Android (още без екран) |
| П6 | **Само през Tor**: връзка между две onion услуги, в поканата няма IP адрес | Tauri, Android APK |
| П7 | Нов ключ на познат човек: общи проверени контакти го потвърждават, без сървър и без лог | Навсякъде |
| Н8/Н9 | NAT лаборатория и fuzz тестове | Разработка |

Tor срещу истинската мрежа е проверен в CI (стартиране за ~4 с, onion връзка за ~11 с). Все още не е пробван на истински телефони.

## ⚠️ Честно за ограниченията

Не продаваме „невъзможно за хакване“. Ето какво трябва да знаеш:

- **Криптографията не е одитирана от независим екип.** Double Ratchet е собствена реализация по публичната спецификация на Signal, не официалната `libsignal`. CPace (PAKE) е сверен с тестовите вектори, но също не е одитиран.
- **Няма TURN релей по подразбиране.** Строги NAT и корпоративни firewall-и може да блокират връзката. Можеш да добавиш **собствен** TURN сървър.
- **Един сървър с тясна роля:** Cloudflare Worker за кратките покани. Не вижда съобщения, но платформата Cloudflare вижда IP адреси, както всеки хостинг.
- **Изтриването на чат** стига до другия само ако е онлайн.
- **Android и Windows нативните части, mesh радиото и връзката във фона** още не са пробвани на истински устройства.
- **Не можеш да върнеш профила без 12-те думи.** Няма „забравена парола“, защото няма кой да я върне.

Модел на заплахите: [[THREAT_MODEL.md](https://github.com/biramentv-ux/p2p-pure/blob/main/docs/THREAT_MODEL.md)](https://github.com/biramentv-ux/p2p-pure/blob/main/docs/THREAT_MODEL.md) · Протокол: [[PROTOCOL.md](https://github.com/biramentv-ux/p2p-pure/blob/main/docs/PROTOCOL.md)](https://github.com/biramentv-ux/p2p-pure/blob/main/docs/PROTOCOL.md) · Сигурност: [[SECURITY.md](https://github.com/biramentv-ux/p2p-pure/blob/main/SECURITY.md)](https://github.com/biramentv-ux/p2p-pure/blob/main/SECURITY.md)

## ❓ Често задавани въпроси

**Нужен ли ми е акаунт или телефонен номер?** Не. Профилът е ключ на устройството.

**Какво става, ако изгубя телефона?** Нов телефон + 12-те думи = същият профил. Чатовете не се връщат (няма облак), контактите се възстановяват само ако си ги преместил по-рано.

**Вижда ли някой съобщенията ми?** Не по пътя: те са шифровани от край до край. Но ако телефонът ти е отключен и в чужди ръце, вижда се всичко. Затова има автоматично заключване и бутон за паника.

**Защо не се свързва?** Опитайте и двамата в една Wi‑Fi мрежа за първото сдвояване, или ползвайте собствен TURN.

**Могат ли да ми пишат непознати?** Не. Връзка става само след размяна на покана; известия идват само от познати.

**Безплатно ли е? Отворен ли е кодът?** Да и да. Код: [[p2p-pure](https://github.com/biramentv-ux/p2p-pure)](https://github.com/biramentv-ux/p2p-pure). Издания: [[p2p-pure-releases](https://github.com/biramentv-ux/p2p-pure-releases)](https://github.com/biramentv-ux/p2p-pure-releases).

## 🧰 За разработчици

```bash
git clone https://github.com/biramentv-ux/p2p-pure.git
cd p2p-pure
npm ci
npm run dev        # http://localhost:5173
```

- Стек: React + TypeScript + Vite, WebRTC Data Channel, WebCrypto, IndexedDB, PWA, Capacitor, Tauri, Electron.
- Над 1200 unit теста (Vitest), браузърни e2e (Playwright), fuzz (fast-check), NAT лаборатория.
- Нуждаеш се от Node.js 22.12+ и Git. Пълно ръководство: [[README](https://github.com/biramentv-ux/p2p-pure#readme)](https://github.com/biramentv-ux/p2p-pure#readme).

## 🗺️ Накъде вървим

- Одит на криптографията от независим екип.
- Реален тест на два телефона: APK с Tor и връзка във фона.
- Екран за mesh (изпращане и показване в чата).
- Публикуване в F-Droid; iOS през TestFlight.

## 🤝 Как да помогнеш

Пробвай го на реални устройства и отвори [[issue](https://github.com/biramentv-ux/p2p-pure/issues)](https://github.com/biramentv-ux/p2p-pure/issues): коя мрежа не се свърза, на кой телефон, какво видя. Уязвимости докладвай поверително (виж [[SECURITY.md](https://github.com/biramentv-ux/p2p-pure/blob/main/SECURITY.md)](https://github.com/biramentv-ux/p2p-pure/blob/main/SECURITY.md)), не в публичен issue.

---

<a id="-english"></a>

# 🇬🇧 English

## 🎯 Why does this exist?

Most messengers ask for your phone number, keep your metadata in someone else's cloud and say "trust us". This is the opposite: **messages are encrypted on your device and travel directly to the other person** over WebRTC. There is no central account database, no SMS or email verification, and no cloud that can be hacked, bought or forced to hand over data.

Your identity is a key that lives only on your device. Lose the device and you restore it with **12 words** (BIP39). That's it.

## ⚡ Try it in 60 seconds

1. Open **[[dyrakarmy.online/app](https://dyrakarmy.online/app/)](https://dyrakarmy.online/app/)** on your phone or computer. Nothing to install.
2. Tap "Create identity" (passkey or password) and **write the 12 words on paper**.
3. Show your QR to the person next to you. They scan it, then you scan theirs.
4. Both of you see **12 verification words**. If they match, nobody is in the middle. Tap "Words match".
5. Chat, send photos and files, call. It all goes directly between you.

> 💡 For the very first pairing, use the same Wi‑Fi network. Some mobile networks block direct connections (see "Honest limitations").

## ✨ What you can do

| | Feature | In short |
|---|---|---|
| 🪪 | Identity without sign-up | Passkey or password → `did:key` identity. No email, no SMS. |
| 🔑 | Recovery | 12 words, written down once. |
| 💬 | Encrypted chats | Double Ratchet; history in IndexedDB, AES-GCM encrypted. |
| 🔢 | 12 verification words | Derived from both public keys (132 bits). If they match, the link is clean. |
| 📎 | Files up to 100 MB | Direct; an interrupted file resumes where it stopped. |
| 📞 | Audio and video | DTLS‑SRTP, screen sharing, camera switch, moves with you when the network changes. |
| 👥 | Groups up to 9 | Admin, name, picture; a new member can't see old history. |
| ⏱️ | Disappearing messages | 5 minutes, 1 hour, 1 day or 1 week, the same for everyone in the chat. |
| 🔒 | Lock and panic button | "Erase everything from this device" works from the lock screen too. |
| 📲 | New phone | Move identity and contacts with a QR, encrypted, no server. |
| 🌍 | 6 languages | BG, EN, RU, DE, ES, PT. The website has 8. |
| 🖥️ | Everywhere | Web/PWA, Windows, Linux, Android (signed APK), Chrome extension. |

## 🔗 Seven ways to meet

| # | Way | Where you are | Server? |
|---|---|---|---|
| 1 | **QR face to face** | Together | No |
| 2 | **Short code** (5 characters + 3 words, PAKE) | Apart | Sees only the room number and ciphertext |
| 3 | **Bluetooth** | Together, in the app | No |
| 4 | **QR + sound** | Together | No |
| 5 | **QR + light** | Together, with a camera | No |
| 6 | **Mutual friend** | Apart | No (uses already-encrypted links) |
| 7 | **Telegram bot / pasted invite** | Apart | Telegram sees the invite |

After **every** method you compare the 12 words over another channel. That is your main protection.
Details: [[docs/CONNECTING.md](https://github.com/biramentv-ux/p2p-pure/blob/main/docs/CONNECTING.md)](https://github.com/biramentv-ux/p2p-pure/blob/main/docs/CONNECTING.md)

## 🧭 How it works, no jargon

```mermaid
flowchart LR
  A["📱 You"] -- "WebRTC · end-to-end encrypted" --> B["📱 Your contact"]
  A -. "signed invite, 10 min" .-> W[("Signalling Worker")]
  W -. "only relays" .-> B
```

- **Signalling** is only the "introduction": two devices swap one signed invite. After that the conversation is direct.
- **Encryption** is a Double Ratchet: every message gets a fresh key. A stolen key doesn't unlock past messages, and the future heals itself.
- **On the device** everything (history, contacts, files) is encrypted; keys exist in memory only after you unlock.
- **The local QR mode makes no signalling network request at all.**

## 🧪 Experiments (off by default)

| Code | Idea | Where |
|---|---|---|
| P3 | Notifications without a push server: an Android foreground service keeps links alive with the screen off | Android |
| P4 | Own UDP transport when WebRTC fails (strict NATs) | Electron, Tauri, Android |
| P5 | Mesh over Bluetooth, Wi‑Fi Aware and LoRa | Core + Android (no screen yet) |
| P6 | **Tor only**: a link between two onion services, no IP address in the invite | Tauri, Android APK |
| P7 | New key of someone you know: mutual verified contacts vouch for it, no server, no log | Everywhere |
| N8/N9 | NAT lab and fuzz tests | Development |

Tor against the real network is verified in CI (bootstrap ~4 s, onion link ~11 s). It has not yet been tried on real phones.

## ⚠️ Honest limitations

We don't sell "unhackable". Here is what you should know:

- **The cryptography has not been audited by an independent team.** The Double Ratchet is our own implementation of Signal's public specification, not the official `libsignal`. CPace (PAKE) matches the test vectors but is not audited either.
- **No TURN relay by default.** Strict NATs and corporate firewalls may block the link. You can add **your own** TURN server.
- **One server with a narrow role:** a Cloudflare Worker for the short invites. It sees no messages, but the Cloudflare platform sees IP addresses, like any host.
- **Deleting a chat** reaches the other side only if they are online.
- **The native Android and Windows parts, the mesh radio and the background link** haven't been tried on real devices yet.
- **Without the 12 words you cannot recover the identity.** There is no "forgot password": nobody exists who could reset it.

Threat model: [[THREAT_MODEL.md](https://github.com/biramentv-ux/p2p-pure/blob/main/docs/THREAT_MODEL.md)](https://github.com/biramentv-ux/p2p-pure/blob/main/docs/THREAT_MODEL.md) · Protocol: [[PROTOCOL.md](https://github.com/biramentv-ux/p2p-pure/blob/main/docs/PROTOCOL.md)](https://github.com/biramentv-ux/p2p-pure/blob/main/docs/PROTOCOL.md) · Security: [[SECURITY.md](https://github.com/biramentv-ux/p2p-pure/blob/main/SECURITY.md)](https://github.com/biramentv-ux/p2p-pure/blob/main/SECURITY.md)

## ❓ FAQ

**Do I need an account or a phone number?** No. Your identity is a key on your device.

**What if I lose my phone?** New phone + the 12 words = the same identity. Chats don't come back (no cloud); contacts return only if you moved them earlier.

**Can anyone read my messages?** Not on the way: they are end-to-end encrypted. But an unlocked phone in the wrong hands shows everything. That's why there is auto-lock and a panic button.

**Why won't it connect?** Try the same Wi‑Fi for the first pairing, or use your own TURN.

**Can strangers message me?** No. A link exists only after an invite exchange; notifications come only from people you know.

**Is it free? Is the code open?** Yes and yes. Code: [[p2p-pure](https://github.com/biramentv-ux/p2p-pure)](https://github.com/biramentv-ux/p2p-pure). Releases: [[p2p-pure-releases](https://github.com/biramentv-ux/p2p-pure-releases)](https://github.com/biramentv-ux/p2p-pure-releases).

## 🧰 For developers

```bash
git clone https://github.com/biramentv-ux/p2p-pure.git
cd p2p-pure
npm ci
npm run dev        # http://localhost:5173
```

- Stack: React + TypeScript + Vite, WebRTC Data Channel, WebCrypto, IndexedDB, PWA, Capacitor, Tauri, Electron.
- 1200+ unit tests (Vitest), browser e2e (Playwright), fuzzing (fast-check), NAT lab.
- Needs Node.js 22.12+ and Git. Full guide: [[README](https://github.com/biramentv-ux/p2p-pure#readme)](https://github.com/biramentv-ux/p2p-pure#readme).

## 🗺️ Where we are going

- An independent audit of the cryptography.
- A real two-phone test: the Tor APK and the background link.
- A mesh screen (send and show in the chat).
- F-Droid publication; iOS through TestFlight.

## 🤝 How to help

Try it on real devices and open an [[issue](https://github.com/biramentv-ux/p2p-pure/issues)](https://github.com/biramentv-ux/p2p-pure/issues): which network failed, on which phone, what you saw. Report vulnerabilities privately (see [[SECURITY.md](https://github.com/biramentv-ux/p2p-pure/blob/main/SECURITY.md)](https://github.com/biramentv-ux/p2p-pure/blob/main/SECURITY.md)), not in a public issue.