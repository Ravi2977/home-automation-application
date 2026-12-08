# Smart Home Automation PRD

**Date:** 2026-12-08

ESP32 boards se ghar ke appliances ko React Native app (Android + iOS) se control karne ka system. Paas mein ho to Bluetooth (BLE) se, door ho to WiFi/cloud se, aur deewar ke purane switch bhi chalte rahenge. Saare customers, homes, devices aur appliance names admin panel se manage honge.

---

## 1. Overview

V1 ka goal: ek installed ghar mein har authorized user apne phone se appliance ON/OFF kar sake, chahe internet ho ya na ho (BLE range mein), aur har change sab users ko 1-2 second mein dikhe.

### Goals

- Ek hi app Android aur iOS dono pe (React Native).
- **Hybrid control:** board BLE range mein ho to BLE se, warna cloud (WiFi + MQTT) se. User ko kuch choose nahi karna padega.
- Deewar ke manual switch bhi chalte rahein aur unka status app mein sync ho.
- **Multi-tenant:** multiple customers, har customer ke multiple homes, har home ke multiple users.
- Customer, home, device, room aur appliance ka setup **admin panel** se ho; installation **technician** kare.
- Ek board pe 1 se 8 channels (flexible), har channel = ek appliance.

### V1 mein nahi hoga (baad ke phases)

- Fan speed / dimming (sirf ON/OFF)
- Schedules, timers, scenes
- Alexa / Google Assistant
- Energy monitoring
- Customer ka khud sign-up (sirf admin customer banayega)

---

## 2. Roles aur permissions

Chaar roles hain. Admin aur Technician company ke log hain; Owner aur Member customer ke ghar ke log.

| Role | Kahan login | Kya kar sakta hai | Kya nahi kar sakta |
| --- | --- | --- | --- |
| Super Admin | Admin panel (web) | Customers, homes, rooms, devices, channels, technicians, firmware sab manage; sab logs dekhna | - |
| Technician | Mobile app (installer mode) | Assigned installation jobs dekhna, board ko WiFi se jodna (BLE provisioning), channels test karna, job complete mark karna | Customer banana/delete karna, appliances control karna (job complete hone ke baad) |
| Owner | Mobile app | Apne homes ke saare appliances control karna; members invite/remove karna; member permissions set karna; rooms aur appliances ka display name aur icon badalna | Device add/remove karna, channel count badalna (ye admin ka kaam) |
| Member / Guest | Mobile app | Sirf allowed rooms/appliances control karna. Guest access ki expiry date ho sakti hai | Members add karna, naam badalna |

**Permission levels (member ke liye):** poora home / selected rooms / selected appliances. Ek user multiple homes mein alag-alag role rakh sakta hai (jaise apne ghar mein Owner, rishtedaar ke ghar mein Guest).

---

## 3. Architecture

```
 ┌──────────────────────────┐                       ┌──────────────────────────┐
 │        Mobile app        │                       │       Admin panel        │
 │ React Native · Android+iOS│                      │      React web app       │
 │ Owner, Member, Technician│                       │     Sirf Super Admin     │
 └──┬───────────┬───────────┘                       └────────────┬─────────────┘
    │           │ HTTPS + WebSocket                    HTTPS      │
    │           └──────────────────┐        ┌────────────────────┘
    │                              ▼        ▼
    │  ┌────────────┐      ┌─────────────────────────┐      ┌──────────────────────┐
    │  │ SMS / Push │◄─────│    Backend (NestJS)     │◄────►│  PostgreSQL + Redis  │
    │  │ OTP (live) │      │  REST API + WebSocket   │      │ Customers, homes,    │
    │  │ FCM + APNs │      │  Auth, OTP, permissions │      │ devices, online, OTP │
    │  └────────────┘      │  Devices, logs, OTA     │      └──────────────────────┘
    │                      └────────────┬────────────┘
    │ BLE                               │ commands / state
    │ (paas mein,          ┌────────────▼────────────┐
    │  bina internet)      │   MQTT broker (EMQX)    │
    │                      │ TLS, har board ka login │
    │                      └────────────┬────────────┘
    │                                   │ MQTT over WiFi
 ┌──┼───────────────────────────────────┼──────────────── Customer ka ghar ──┐
 │  │                      ┌────────────▼────────────┐                       │
 │  └─────────────────────►│       ESP32 board       │                       │
 │  ┌──────────────────┐   │ NimBLE server + MQTT    │   ┌────────────────┐  │
 │  │ Deewar ke switch │──►│ State NVS mein save     │──►│  Relays (1-8)  │  │
 │  │  toggle signal   │   │ Manual switch read, OTA │   │ Fan, light...  │  │
 │  └──────────────────┘   └─────────────────────────┘   └────────────────┘  │
 └───────────────────────────────────────────────────────────────────────────┘
```

- **Cloud path:** app → backend (permission check) → MQTT → board.
- **BLE path:** app seedha board se baat karti hai, backend bypass. Isliye bina internet ke bhi chalta hai.
- Dono raaston se board apna state cloud ko report karta hai.

---

## 4. Hardware aur firmware

Har ghar mein ek ya zyada ESP32 boards lagenge. Har board ek relay module (1-8 channels) chalayega aur deewar ke switches ko read karega.

### Hardware (per board)

- ESP32 (WiFi + BLE dono tested)
- Relay module, 1-8 channel (admin batayega kitne)
- Har channel ke liye ek manual switch input (GPIO, safe isolation ke saath)
- 5V power supply (HLK-PM01 jaisa) + proper enclosure
- Ek **reset/pairing button** aur ek **status LED**

### Firmware ke kaam

1. **Relay control:** command aaye to relay ON/OFF, phir naya state report kare.
2. **Manual switch:** switch palte (upar ya neeche) to us channel ka state toggle ho. Debounce 50ms. Change cloud ko aur BLE se jude phones ko report ho.
3. **BLE server (NimBLE):** apne device ID ke saath advertise kare; authorized command maane; state notify kare.
4. **WiFi + MQTT:** ghar ke WiFi se jude, MQTT broker se TLS pe connect ho, commands le, state publish kare. Connection tootne pe auto-reconnect (backoff ke saath).
5. **Power restore:** har channel ka last state NVS mein save ho. Bijli aane pe admin ki setting ke hisaab se: last state / hamesha OFF / hamesha ON.
6. **Heartbeat:** har 30 second mein "main online hoon" + WiFi signal strength. MQTT Last-Will se offline turant pata chale.
7. **OTA update:** cloud se command aaye to HTTPS se naya firmware download karke install kare; fail ho to purane pe wapas aaye.
8. **Factory reset:** button 10 second dabane pe WiFi credentials mit jaayein aur board provisioning mode mein aa jaye.

### Board pe kya store hoga (NVS, encrypted)

- Device serial, device secret key
- WiFi SSID/password, MQTT credentials
- Channel states aur power-restore settings
- Server ki public key (BLE tokens verify karne ke liye)

---

## 5. Connection logic (BLE ↔ cloud)

App mein ek **Connection Manager** hoga. UI sirf bolega "Channel 2 ON karo"; Connection Manager decide karega ki command BLE se jaye ya cloud se.

### Command bhejne ka order

1. Board BLE pe connected hai aur signal theek hai (RSSI > -85 dBm)? → **BLE se** bhejo. Target: 300ms ke andar ACK.
2. BLE fail ho ya ACK na aaye (1.5 second) → apne aap **cloud (MQTT)** se wahi command bhejo.
3. Internet bhi nahi hai → button disabled, "Device offline" dikhao.

### BLE connect kab hoga

- App foreground mein aate hi current home ke boards ke liye scan shuru.
- Board mila aur signal acha hai → connect. Signal 10 second tak kamzor raha ya disconnect hua → cloud mode.
- App background mein jaaye → BLE disconnect (battery bachane ke liye, iOS ki limits bhi).
- Ek board pe ek time pe max 3 BLE connections. Chauthe phone ko automatically cloud se chalaya jaayega.

### State sync (sabko same dikhe)

- Board **har** change (BLE command, cloud command, manual switch, power restore) MQTT pe publish karega. Is wajah se cloud ke paas hamesha latest state rahega.
- Agar board ka internet band hai aur BLE se change hua, to board WiFi wapas aate hi poora current state publish karega.
- Backend WebSocket se ghar ke saare logged-in users ko naya state push karega.
- Har state message mein ek badhta hua **sequence number** hoga, taaki purana message naye state ko overwrite na kare.

### UI behaviour

- **Optimistic update:** tap karte hi button ON dikhe (halke loading indicator ke saath). ACK na aaye to wapas pehle jaisa ho jaye aur error toast.
- Har appliance pe chhota indicator: BLE / Cloud / Offline (sirf info ke liye).

---

## 6. Data model

PostgreSQL mein ye main tables honge. Har table mein `id` (UUID), `created_at`, `updated_at` bhi rahenge.

| Table | Main fields | Note |
| --- | --- | --- |
| `admins` | name, email, password_hash, role | Admin panel login |
| `technicians` | name, phone, active | App installer mode |
| `users` | phone, name, email (optional) | Owner/Member dono yahi |
| `customers` | name, phone, email, address, owner_user_id, status | Admin banata hai |
| `homes` | customer_id, name, address, timezone | Ek customer ke kai homes |
| `rooms` | home_id, name, icon, sort_order | Owner naam badal sakta hai |
| `devices` | serial, secret_hash, mqtt_username, channel_count (1-8), home_id, status, firmware_version, last_seen_at, wifi_rssi | Status: stock / assigned / online / offline / retired |
| `channels` | device_id, channel_no, room_id, name, type (light/fan/socket/ac/other), state, power_restore (last/off/on), state_seq | Ek channel = ek appliance |
| `home_members` | home_id, user_id, role (owner/member/guest), access_scope (home/rooms/channels), expires_at | User ↔ home link |
| `member_permissions` | home_member_id, room_id ya channel_id | Sirf scoped access ke liye |
| `invitations` | home_id, phone, role, scope, invited_by, status | Member invite |
| `installation_jobs` | home_id, device_id, technician_id, status, scheduled_at, completed_at, notes | Technician ka kaam |
| `activity_logs` | channel_id, user_id, action, source (ble/cloud/manual/schedule), created_at | Kisne kya kiya |
| `firmware_releases` | version, file_url, checksum, notes, is_stable | OTA ke liye |
| `otp_requests` | phone, otp_hash, expires_at, attempts | Login |
| `user_devices` | user_id, push_token, platform, ble_token_expires_at | Push + BLE token |

---

## 7. Admin panel

React web app, sirf Super Admin ke liye (email + password + optional 2FA).

| Module | Features |
| --- | --- |
| Dashboard | Total customers, homes, devices; online/offline count; aaj ki installations; offline alerts |
| Customers | List + search; add/edit/block; customer ke homes dekhna; owner ka mobile number set karna (isi se woh app mein login karega) |
| Homes & Rooms | Customer ke andar home banana; rooms add/edit/reorder |
| Devices (inventory) | Board add karna (serial, channel count); secret key auto-generate; QR code print; status filter (stock/assigned/online/offline); board ko home pe assign/unassign; board replace karna (purane channels naye board pe shift) |
| Channels | Har channel ka room, naam, type, icon, power-restore setting |
| Technicians | Add/edit/deactivate; installation job assign karna |
| Installation jobs | Job banana (home + device + technician + date); status track karna (pending / in progress / done / failed) |
| Users & members | Kisi home ke members dekhna; owner badalna; kisi user ka access hatana |
| Activity logs | Filter by home / device / user / date; source (BLE/cloud/manual) |
| Firmware / OTA | Naya firmware upload; pehle kuch boards pe test, phir sab pe rollout; har board ka version |
| Settings | OTP mode (test/live), SMS provider keys, app version force-update |

---

## 8. Device lifecycle aur installation flow

Board ka status in steps se aage badhta hai: **stock → assigned → online ⇄ offline → retired**.

### A. Stock mein daalna (Admin)

1. ESP32 pe firmware flash karo.
2. Admin panel mein "Add Device": serial number + channel count.
3. Backend secret key aur MQTT credentials banata hai; ye ek baar board mein likhe jaate hain (USB se ya pehli BLE setup pe).
4. QR code print karke board pe lagao. Status: **stock**.

### B. Customer setup (Admin)

1. "Add Customer": naam, mobile, email, address.
2. "Add Home" aur rooms banao.
3. Board ko home pe assign karo aur har channel ka room, naam, type set karo.
4. Installation job banao aur technician assign karo. Status: **assigned**.

### C. Installation (Technician, customer ke ghar)

1. Technician app mein job kholta hai.
2. Board ka QR scan karta hai → app match karti hai ki yahi board is job ka hai.
3. App BLE se board se judti hai.
4. App ghar ke WiFi networks dikhati hai; technician WiFi chunta hai aur password daalta hai → BLE se board ko jaata hai.
5. Board WiFi aur MQTT se judta hai → backend status **online** karta hai.
6. App har channel ko ek-ek karke ON/OFF test karti hai; technician manual switch bhi test karta hai aur tick karta hai.
7. "Complete Job" → customer (owner) ko SMS/WhatsApp jaata hai ki app download karke login karein.

### D. Baad mein

- **WiFi password badla:** owner app se "Change WiFi" (BLE range mein hona zaroori), ya technician visit.
- **Board kharab:** admin naya board assign kare → "Replace device" se saare channel settings naye board pe; purana **retired**.
- **Customer ne service band ki:** admin board unassign kare; board factory reset ho kar wapas **stock** mein.

---

## 9. Mobile app

Ek hi app hogi; login ke baad role ke hisaab se screens dikhengi. Technician ka number `technicians` table mein hai to installer mode khulega.

### Technician mode

- Aaj ke / pending installation jobs ki list
- Job detail: customer, address, devices, channels
- QR scan → BLE connect → WiFi setup → channel test → complete
- Board diagnostics: signal strength, firmware version, online status

### Customer mode (Owner + Member)

| Screen | Kya hoga |
| --- | --- |
| Login | Mobile number → OTP → naam (pehli baar) |
| Home switcher | Ek se zyada homes ho to upar dropdown |
| Home dashboard | Rooms ke tabs/cards; har appliance ka ON/OFF button, icon, connection indicator (BLE/Cloud/Offline) |
| Room screen | Us room ke saare appliances; "All OFF" button |
| Appliance detail | Rename, icon, recent activity (kisne kab on/off kiya) |
| Members (sirf Owner) | Member list; invite by mobile number; role aur scope (poora home / rooms / appliances); guest expiry; remove |
| Notifications | Device offline, naya member joined, invite |
| Settings | Profile, Change WiFi (owner, BLE range mein), logout |

### Platform zaroorat

- **Android:** Bluetooth Scan/Connect + Location permission (Android 11 aur neeche), camera (QR).
- **iOS:** NSBluetoothAlwaysUsageDescription, camera; iOS pe MAC address nahi milta, isliye board ko uske advertised **device ID** se pehchanenge.
- Push notifications: FCM (Android) + APNs (iOS).

---

## 10. Login, OTP aur security

### Login

- Mobile number + 6 digit OTP. OTP 5 minute valid, max 5 attempts, ek number pe 1 minute mein ek hi OTP.
- Login ke baad **access token** (15 minute) + **refresh token** (30 din). Refresh token phone ke secure storage (Keychain/Keystore) mein.
- Sirf wahi number login kar payega jo admin ne owner banaya ho, technician ho, ya kisi invite mein ho.

### OTP test mode (abhi ke liye)

- Backend setting: `OTP_MODE=test` ya `live`.
- **Test mode:** SMS nahi jaayega; OTP API response mein aayega aur app ke OTP screen pe dikh jaayega ("Test OTP: 482913").
- **Live mode:** OTP SMS/WhatsApp se jaayega (MSG91 / Twilio, baad mein decide). Response mein OTP kabhi nahi aayega.
- Production build mein test mode galti se on na rahe, isliye admin panel pe ek red banner dikhega jab test mode on ho.

### BLE security (offline bhi safe)

1. Login pe server user ko ek **BLE token** deta hai: user ID, allowed devices/channels, expiry (7 din). Server ki private key se signed.
2. BLE connect hote hi app ye token board ko bhejti hai; board server ki public key se verify karta hai. Galat ya expired token → connection reject.
3. Har command mein badhta counter + HMAC, taaki koi command record karke dobara na chala sake (replay attack).
4. Jis user ka access hataya gaya hai, uska BLE token expiry tak chal sakta hai. Board online ho to server use turant revoke list bhej dega.

### Cloud security

- MQTT TLS (port 8883); har board ka alag username/password.
- Broker ACL: board sirf apne `devices/<serial>/...` topics pe read/write kar sake.
- Mobile app MQTT se direct nahi judegi; app sirf backend (HTTPS + WebSocket) se baat karegi. Backend permission check karke command board ko bhejega.
- Admin panel: strong password + 2FA, rate limiting, saare admin actions ka audit log.

---

## 11. API aur MQTT

### REST API (main endpoints)

| Group | Endpoints |
| --- | --- |
| Auth | `POST /auth/otp/request`, `POST /auth/otp/verify`, `POST /auth/refresh`, `POST /auth/logout` |
| Me | `GET /me`, `GET /me/homes`, `GET /me/ble-token` |
| Homes | `GET /homes/:id` (rooms + channels + states), `PATCH /rooms/:id`, `PATCH /channels/:id` (naam/icon) |
| Control | `POST /channels/:id/command` `{ state: "on" }` (cloud path) |
| Members | `GET/POST /homes/:id/members`, `PATCH/DELETE /members/:id` |
| Technician | `GET /tech/jobs`, `GET /tech/jobs/:id`, `POST /tech/jobs/:id/complete` |
| Activity | `GET /homes/:id/activity` |
| Admin | `/admin/customers`, `/admin/homes`, `/admin/devices`, `/admin/channels`, `/admin/technicians`, `/admin/jobs`, `/admin/firmware`, `/admin/logs` |

**WebSocket** (`/ws`): login ke baad app subscribe karti hai; server bhejta hai `channel.state`, `device.online`, `device.offline`.

### MQTT topics

| Topic | Direction | Payload (example) |
| --- | --- | --- |
| `devices/<serial>/cmd` | Cloud → board | `{ "id": "c-91", "ch": 2, "state": 1 }` |
| `devices/<serial>/ack` | Board → cloud | `{ "id": "c-91", "ok": true }` |
| `devices/<serial>/state` | Board → cloud (retained) | `{ "seq": 1042, "ch": [1,0,1,0], "src": "manual" }` |
| `devices/<serial>/status` | Board → cloud (retained, Last-Will) | `{ "online": true, "rssi": -61, "fw": "1.0.3" }` |
| `devices/<serial>/ota` | Cloud → board | `{ "url": "...", "sha256": "..." }` |
| `devices/<serial>/config` | Cloud → board | channel count, power-restore settings, revoke list |

### BLE GATT service

- **Auth** characteristic (write): BLE token
- **Command** characteristic (write): `{ ch, state, counter, hmac }`
- **State** characteristic (notify): sab channels ka current state
- **WiFi provisioning** characteristic (write): SSID + password (encrypted), sirf technician/owner token ke saath
- **Info** characteristic (read): serial, firmware version, WiFi status

---

## 12. Tech stack aur non-functional requirements

### Tech stack

| Part | Technology |
| --- | --- |
| Mobile app | React Native (TypeScript), react-native-ble-plx, React Navigation, Zustand, TanStack Query, react-native-vision-camera (QR), react-native-keychain, Firebase Messaging |
| Admin panel | React + Vite (TypeScript), Ant Design ya MUI, TanStack Query |
| Backend | Node.js + NestJS (TypeScript), Prisma ORM, Socket.IO |
| Database | PostgreSQL + Redis (online status, OTP rate limit, cache) |
| MQTT broker | EMQX (self-hosted Docker), TLS + per-device auth via backend |
| Firmware | ESP32, Arduino framework + PlatformIO, NimBLE-Arduino, esp-mqtt, ArduinoJson, Preferences (NVS) |
| Hosting | Ek VPS se start (DigitalOcean / AWS Lightsail), Docker Compose; baad mein scale |
| Code structure | Monorepo: `apps/mobile`, `apps/admin`, `apps/backend`, `firmware/`, `packages/shared` (common types) |

### Non-functional requirements

| Requirement | Target |
| --- | --- |
| BLE command → relay | < 300 ms |
| Cloud command → relay | < 1.5 s (normal 4G/WiFi pe) |
| Manual switch change app mein dikhe | < 2 s (internet ho to) |
| Device offline detect | < 60 s |
| Scale (v1) | 1,000 homes / 5,000 devices ek server pe |
| Board uptime | Reboot ke bina hafton chale; watchdog se auto-recover |
| App support | Android 8+ aur iOS 14+ |
| Data | Activity logs 90 din rakhe jaayein |

---

## 13. Phases

Pehle ek board ko end-to-end (cloud + BLE) chalana hai, uske baad multi-user aur admin ka poora kaam.

1. **Phase 1: Foundation**
    - Firmware: relays, manual switch, MQTT, state report, NVS
    - Backend: auth (OTP test mode), customers/homes/rooms/devices/channels, MQTT bridge, WebSocket
    - Admin panel: customers, homes, devices, channels
    - Done jab: admin panel se setup kiya hua board cloud se ON/OFF ho aur manual switch ka state backend mein dikhe
2. **Phase 2: Mobile app + BLE**
    - Login, home dashboard, rooms, appliance control
    - Firmware BLE server + token auth
    - Connection Manager (BLE ↔ cloud fallback), optimistic UI
    - Done jab: internet band karne pe bhi range mein BLE se control ho, aur internet aane pe state sync ho
3. **Phase 3: Technician + members**
    - Installation jobs, QR scan, BLE WiFi provisioning, channel test
    - Member invite, permissions, guest expiry
    - Activity logs, push notifications
4. **Phase 4: Production ready**
    - OTA updates, live OTP (SMS provider), monitoring/alerts
    - Play Store + App Store release
5. **Phase 5 (baad mein)**
    - Schedules/timers, scenes, fan speed/dimming, Alexa/Google, energy monitoring

---

## 14. Open questions

- [ ] Relay module kaunsa hoga (normal relay ya SSR)? AC/geyser jaise heavy load ke liye contactor chahiye?
- [ ] Manual switch wiring: low-voltage input (safe) ya 230V sense module (optocoupler)? Electrician se final karna hai.
- [ ] Server kahan host karna hai: DigitalOcean, AWS ya koi Indian provider?
- [ ] Live OTP ke liye SMS provider: MSG91, Twilio ya WhatsApp?
- [ ] Same WiFi pe local network control (bina internet, BLE range ke bahar) v1 mein chahiye ya baad mein?
- [ ] App ka naam, logo aur brand colours
- [ ] Customer se subscription/payment lena hai? (Abhi scope mein nahi)
