# Live Stream — Frontend Integration Guide

MiniPC (Python servis) dan mashina kameralari (ichki/tashqi) va mikrofon oqimini brauzerga **WebRTC** orqali uzatadi. Signaling **SockJS + STOMP** orqali gateway ustidan amalga oshadi.

Ishlaydigan to'liq namuna: [`web_test.html`](web_test.html) — frontend shu logikani takrorlashi kerak.

---

## 1. Umumiy arxitektura

```
 Browser (Frontend)                 Gateway (STOMP/SockJS)               MiniPC (Python)
 ──────────────────                 ──────────────────────               ───────────────
 1. WS ulanish + STOMP CONNECT ───────────►
 2. SUBSCRIBE signal topic ───────────────►
 3. START_STREAM ─────────────────────────►  topic relay  ──────────────► offer yaratadi
 4.                                   ◄──────────────────────────────── OFFER (SDP)
 5. ANSWER (SDP) ─────────────────────────►  ─────────────────────────►
 6. ICE_TO_MINIPC ◄───────────────────────►  ◄──────────────────────── ICE_TO_WEB
 7. ◄════════════ WebRTC media (video x1-2 + audio) ═══════════════════
 8. STOP_STREAM ──────────────────────────►  ─────────────────────────► resurslarni tozalaydi
```

Muhim: **OFFER ni MiniPC yaratadi**, brauzer faqat ANSWER qaytaradi. Brauzer `getUserMedia` ishlatmaydi, faqat qabul qiladi.

---

## 2. Kerakli ma'lumotlar

| Parametr | Nima | Qayerdan olinadi |
|---|---|---|
| `token` | Bearer JWT | Sizning auth tizimingiz (testda `http://127.0.0.1:8787/token`) |
| `serialNumber` | MiniPC seriya raqami (masalan `1613a0b4be18b91e`) | Truck/device ma'lumotlaridan (testda `http://127.0.0.1:8787/info`) |
| `miniSid` | MiniPC ning WS session ID si | **`miniSid = serialNumber`** (MiniPC sobit shu ID bilan ulanadi, qidirish shart emas) |
| `webSid` | Brauzerning o'z session ID si | Frontend o'zi generatsiya qiladi (8 ta `a-z0-9`) |

> ✅ MiniPC SockJS session ID sifatida har doim o'zining `serialNumber` ini ishlatadi (`app.py`). Shuning uchun MiniPC qayta ulansa ham topic o'zgarmaydi va frontendga `miniSid` ni alohida yetkazish kerak emas. Frontend `new LiveStreamClient({ token, serialNumber, miniSid: serialNumber })` deb yaratadi.
>
> ⚠️ Backend jamoasi tasdiqlashi kerak: (1) gateway o'zboshimcha (random bo'lmagan) SockJS session ID ni qabul qiladimi; (2) shu ID bilan eski ulanish yopilmagan paytda MiniPC qayta ulansa nima bo'ladi (rad etiladimi yoki eskisi uziladimi); (3) foydalanuvchi faqat o'ziga tegishli `serialNumber` topiclariga obuna bo'la oladimi (ruxsat tekshiruvi).

---

## 3. Ulanish parametrlari

```js
const WS_BASE           = "wss://dev-gw.tracksafe365.com/services/glsstream/stream";
const GATEWAY_HOST      = "dev-gw.tracksafe365.com";
const SIGNAL_TOPIC_BASE = "/topic/video/stream/signal";
const ICE_SERVERS       = [{ urls: "stun:stun.l.google.com:19302" }];
```

Topiclar:

| Maqsad | Destination |
|---|---|
| Frontend **tinglaydi** (MiniPC → web) | `/topic/video/stream/signal/{serialNumber}/{webSid}` |
| Frontend **yuboradi** (web → MiniPC) | `/topic/video/stream/signal/{serialNumber}/{miniSid}` |
| Xatolar (ixtiyoriy, MiniPC shu topicga obuna) | `/topic/error/{serialNumber}/{sessionId}` |

> `/app/send/signal` (SEND_DEST) ishlatilmaydi — `web_test.html` signalni to'g'ridan-to'g'ri yuqoridagi topicga `SEND` qiladi. **Faqat bitta topicga obuna bo'ling**, aks holda OFFER/ANSWER dublikat bo'ladi va negotiation buziladi.

---

## 4. SockJS + STOMP qatlami

Standart `sockjs-client`/`@stomp/stompjs` ishlatish **shart emas** — loyiha raw WebSocket bilan SockJS protokolini qo'lda gapiradi. Sababi: MiniPC ham aynan shu formatda ishlaydi. Xohlasangiz kutubxona ishlatishingiz mumkin, lekin URL formati va frame'lar bir xil bo'lishi kerak.

**URL:** `{WS_BASE}/{serverId}/{webSid}/websocket`
- `serverId` — 3 xonali random (`000`–`999`)
- `webSid` — 8 belgili random (`a-z0-9`), keyin signalingda `fromSessionId` sifatida ishlatiladi

**SockJS xabar turlari (serverdan):**
| Prefiks | Ma'no |
|---|---|
| `o` | ochildi — e'tibor bermaslik |
| `h` | heartbeat — e'tibor bermaslik |
| `a[...]` | STOMP frame'lar massivi (JSON string lar) |
| `c[...]` | yopildi |

**Yuborish:** har bir STOMP frame `JSON.stringify([frame])` bilan o'raladi.

**STOMP frame formati:** `COMMAND\nheader:value\n...\n\nbody\0`

1. `onopen` da `CONNECT` yuboriladi:
   ```
   CONNECT
   accept-version:1.2
   host:dev-gw.tracksafe365.com
   Authorization:Bearer <token>
   heart-beat:10000,10000
   ```
2. `CONNECTED` kelgach → `SUBSCRIBE` (`id:sub-signal`, `ack:auto`) signal topiciga.
3. `MESSAGE` kelsa — `body` JSON; ichida `{ data: {...signal} }` yoki to'g'ridan signal bo'lishi mumkin:
   ```js
   const payload = ("data" in raw) ? raw.data : raw;
   ```

---

## 5. Signal formatlari

Barcha signallar JSON. Web → MiniPC yuborishda envelope: `{ data: signal, ...signal }`.

### Web → MiniPC

**START_STREAM** — oqimni boshlash:
```json
{
  "type": "START_STREAM",
  "fromUsername": "admin",
  "fromSessionId": "<webSid>",
  "serialNumber": "<serialNumber>",
  "toUsername": "<serialNumber>",
  "toSessionId": "<miniSid>",
  "cameraMode": "all",
  "quality": "720p",
  "audio": true
}
```

| Maydon | Qiymatlar | Izoh |
|---|---|---|
| `cameraMode` | `"in"` \| `"out"` \| `"all"` (`"both"` ham ishlaydi) | `in` — salon, `out` — yo'l, `all` — ikkalasi. Noma'lum qiymat `all` bo'ladi |
| `quality` | `"480p"` \| `"720p"` \| `"1080p"` \| `"2k"` | 640×480@25, 1280×720@30, 1920×1080@30, 2560×1440@30 |
| `audio` | `true` / `false` | Berilmasa MiniPC default (yoqilgan) |

**ANSWER** — OFFER ga javob:
```json
{ "type": "ANSWER", "sdp": "<localDescription.sdp>",
  "fromUsername": "admin", "fromSessionId": "<webSid>",
  "serialNumber": "...", "toUsername": "<serialNumber>", "toSessionId": "<miniSid>" }
```

**ICE_TO_MINIPC** — brauzer ICE kandidati:
```json
{ "type": "ICE_TO_MINIPC",
  "fromUsername": "admin", "fromSessionId": "<webSid>",
  "serialNumber": "...", "toUsername": "<serialNumber>", "toSessionId": "<miniSid>",
  "candidate": { "candidate": "candidate:...", "sdpMid": "0", "sdpMLineIndex": 0 } }
```

**STOP_STREAM** (yoki `HANGUP`) — oqimni to'xtatish; format START_STREAM bilan bir xil, faqat `type` boshqa va `cameraMode/quality/audio` shart emas.

### MiniPC → Web

| `type` | Ma'no | Frontend harakati |
|---|---|---|
| `OFFER` | SDP offer (`sdp`, shuningdek `cameraMode`, `quality`, `audio`) | Yangi `RTCPeerConnection` yarat → `setRemoteDescription` → `createAnswer` → `ANSWER` yubor |
| `ICE_TO_WEB` | ICE kandidat (`candidate.{candidate,sdpMid,sdpMLineIndex}`) | `addIceCandidate` (remote description o'rnatilmagan bo'lsa navbatga qo'y) |

---

## 6. Media treklar

`ontrack` hodisasi tartibi **muhim**:

| `cameraMode` | Video treklar | Audio |
|---|---|---|
| `in` | 1 ta (ichki) | 1 ta (agar `audio: true`) |
| `out` | 1 ta (tashqi) | 1 ta |
| `all` | **1-trek = IN (salon), 2-trek = OUT (yo'l)** | 1 ta |

- Trekda alohida label/ID yo'q — `ontrack` kelish tartibiga tayaning (`videoTracksCount`).
- Har bir video trek uchun **alohida `MediaStream`** yarating: `new MediaStream([event.track])`, aks holda ikkala `<video>` bir xil kamerani ko'rsatadi.
- Audio uchun alohida `<audio autoplay>` elementi.
- Brauzer autoplay siyosati sababli `<video muted autoplay playsinline>` bilan boshlang; ovozni foydalanuvchi tugmasi bilan yoqing (`muted = false`).
- Audio mikrofon `all`/`in` rejimida ichki, `out` rejimida tashqi virtual qurilmadan olinadi.
- Kamera ochilmasa MiniPC **sintetik (test) video**, mikrofon ochilmasa **jim audio** yuboradi — oqim baribir ulanadi.

---

## 7. Tayyor JS klass (copy-paste)

Framework-agnostik (React/Vue/Angular dan chaqirish mumkin).

```js
export class LiveStreamClient {
  constructor({
    token, serialNumber, miniSid,
    wsBase = "wss://dev-gw.tracksafe365.com/services/glsstream/stream",
    host = "dev-gw.tracksafe365.com",
    topicBase = "/topic/video/stream/signal",
    iceServers = [{ urls: "stun:stun.l.google.com:19302" }],
    onStatus = () => {}, onLog = () => {},
    onVideoTrack = () => {},   // (stream, index) index: 0 = IN, 1 = OUT
    onAudioTrack = () => {},   // (stream)
  }) {
    Object.assign(this, { serialNumber, miniSid, wsBase, host, topicBase, iceServers,
                          onStatus, onLog, onVideoTrack, onAudioTrack });
    this.token = token.replace(/^Bearer\s+/i, "").replace(/['"]/g, "").trim();
    this.webSid = Array.from({ length: 8 }, () =>
      "abcdefghijklmnopqrstuvwxyz0123456789"[Math.floor(Math.random() * 36)]).join("");
    this.ws = null; this.pc = null;
    this.pendingIce = []; this.remoteSet = false; this.videoCount = 0;
  }

  // ── STOMP/SockJS ──────────────────────────────────────────
  _frame(cmd, headers = {}, body = "") {
    return [cmd, ...Object.entries(headers).map(([k, v]) => `${k}:${v}`), ""].join("\n")
      + "\n" + body + "\0";
  }
  _parse(raw) {
    raw = raw.replace(/^\n+/, "");
    const z = raw.indexOf("\0"); if (z >= 0) raw = raw.slice(0, z);
    const [head, ...rest] = raw.split("\n\n");
    const lines = head.split("\n");
    const headers = {};
    for (const l of lines.slice(1)) { const p = l.indexOf(":"); if (p > 0) headers[l.slice(0, p).trim()] = l.slice(p + 1).trim(); }
    return { cmd: lines[0].trim(), headers, body: rest.join("\n\n") };
  }
  _send(frame) { if (this.ws?.readyState === WebSocket.OPEN) this.ws.send(JSON.stringify([frame])); }
  _signal(payload) {
    const body = JSON.stringify({ data: payload, ...payload });
    this._send(this._frame("SEND", {
      destination: `${this.topicBase}/${this.serialNumber}/${this.miniSid}`,
      "content-type": "application/json",
      "content-length": new TextEncoder().encode(body).length,
    }, body));
  }
  _base(type) {
    return { type, fromUsername: "admin", fromSessionId: this.webSid,
             serialNumber: this.serialNumber, toUsername: this.serialNumber, toSessionId: this.miniSid };
  }

  connect() {
    return new Promise((resolve, reject) => {
      const serverId = String(Math.floor(Math.random() * 1000)).padStart(3, "0");
      this.ws = new WebSocket(`${this.wsBase}/${serverId}/${this.webSid}/websocket`);
      this.onStatus("connecting");

      this.ws.onopen = () => this._send(this._frame("CONNECT", {
        "accept-version": "1.2", host: this.host,
        Authorization: `Bearer ${this.token}`, "heart-beat": "10000,10000",
      }));

      this.ws.onmessage = async (ev) => {
        const msg = ev.data;
        if (msg === "o" || msg === "h" || msg.startsWith("c")) return;
        if (!msg.startsWith("a")) return;
        for (const fr of JSON.parse(msg.slice(1))) {
          const { cmd, body } = this._parse(fr);
          if (cmd === "CONNECTED") {
            this._send(this._frame("SUBSCRIBE", {
              id: "sub-signal", ack: "auto",
              destination: `${this.topicBase}/${this.serialNumber}/${this.webSid}`,
            }));
            this.onStatus("stomp-connected"); resolve();
          } else if (cmd === "ERROR") {
            this.onStatus("error"); reject(new Error(body));
          } else if (cmd === "MESSAGE") {
            const raw = JSON.parse(body);
            await this._onSignal(raw && "data" in raw ? raw.data : raw);
          }
        }
      };
      this.ws.onerror = () => { this.onStatus("error"); reject(new Error("WS error")); };
      this.ws.onclose = () => this.onStatus("disconnected");
    });
  }

  // ── Actions ───────────────────────────────────────────────
  startStream({ cameraMode = "all", quality = "720p", audio = true } = {}) {
    this._signal({ ...this._base("START_STREAM"), cameraMode, quality, audio });
    this.onStatus("requesting");
  }
  stopStream() {
    this._signal(this._base("STOP_STREAM"));
    this._closePc();
    this.onStatus("stopped");
  }
  disconnect() { this.stopStream(); this.ws?.close(); }

  // ── WebRTC ────────────────────────────────────────────────
  _createPc() {
    this._closePc();
    const pc = (this.pc = new RTCPeerConnection({ iceServers: this.iceServers }));
    this.remoteSet = false; this.pendingIce = []; this.videoCount = 0;

    pc.ontrack = (e) => {
      const stream = new MediaStream([e.track]);        // har trek uchun alohida stream
      if (e.track.kind === "video") this.onVideoTrack(stream, this.videoCount++);
      else this.onAudioTrack(stream);
    };
    pc.onicecandidate = (e) => {
      if (!e.candidate) return;
      this._signal({ ...this._base("ICE_TO_MINIPC"),
        candidate: { candidate: e.candidate.candidate, sdpMid: e.candidate.sdpMid,
                     sdpMLineIndex: e.candidate.sdpMLineIndex } });
    };
    pc.onconnectionstatechange = () => {
      const s = pc.connectionState;
      if (s === "connected") this.onStatus("live");
      if (s === "failed" || s === "closed") this.onStatus("stream-lost");
    };
  }
  _closePc() { try { this.pc?.close(); } catch {} this.pc = null; }

  async _onSignal(p) {
    if (p.type === "OFFER") {
      this._createPc();
      await this.pc.setRemoteDescription({ type: "offer", sdp: p.sdp });
      this.remoteSet = true;
      for (const c of this.pendingIce) await this.pc.addIceCandidate(c);
      this.pendingIce = [];
      const answer = await this.pc.createAnswer();
      await this.pc.setLocalDescription(answer);
      this._signal({ ...this._base("ANSWER"), sdp: this.pc.localDescription.sdp });
    } else if (p.type === "ICE_TO_WEB") {
      const c = p.candidate;
      if (!c?.candidate) return;
      const cand = new RTCIceCandidate({ candidate: c.candidate, sdpMid: c.sdpMid, sdpMLineIndex: c.sdpMLineIndex });
      if (!this.remoteSet || !this.pc) this.pendingIce.push(cand);
      else await this.pc.addIceCandidate(cand).catch((e) => this.onLog("ICE error", e));
    }
  }
}
```

**Ishlatish:**

```js
const client = new LiveStreamClient({
  token, serialNumber, miniSid: serialNumber,   // miniSid = serialNumber
  onStatus: (s) => console.log("status:", s),
  onVideoTrack: (stream, i) => { (i === 0 ? camInEl : camOutEl).srcObject = stream; },
  onAudioTrack: (stream) => { audioEl.srcObject = stream; },
});

await client.connect();
client.startStream({ cameraMode: "all", quality: "720p", audio: true });
// ...
client.stopStream();     // oqimni to'xtatish (WS ochiq qoladi)
client.disconnect();     // komponent unmount bo'lganda
```

HTML:
```html
<video id="camIn"  autoplay playsinline muted></video>
<video id="camOut" autoplay playsinline muted></video>
<audio id="audio"  autoplay playsinline></audio>
```

---

## 8. Statuslar (UI uchun)

`connecting` → `stomp-connected` → `requesting` → `live` → (`stopped` | `stream-lost` | `error` | `disconnected`)

---

## 9. Eslatmalar va tuzoqlar

1. **Token muddati.** JWT `exp` ni ulanishdan oldin tekshiring (`atob(token.split('.')[1])`). Muddati o'tgan token bilan STOMP `ERROR` qaytadi. WS ulangach tokenni yangilash mumkin emas — qayta ulaning.
2. **Bitta topic.** Faqat `.../{serialNumber}/{webSid}` ga obuna bo'ling.
3. **Har START_STREAM yangi sessiya.** MiniPC avvalgi sessiyani (shu `webSid` uchun) tozalab, yangisini boshlaydi. Sifat/kamera rejimini o'zgartirish = `STOP` + `START` (yoki shunchaki yangi `START_STREAM`).
4. **ANSWER dublikati** MiniPC tomonidan e'tiborsiz qoldiriladi, lekin baribir bir marta yuboring.
5. **Uzilish.** MiniPC `disconnected` holatda 5 soniya kutib, keyin sessiyani o'zi tozalaydi; `failed/closed` da darhol. Frontend `stream-lost` ni ushlab, foydalanuvchiga "Qayta ulash" taklif qilsin (yangi `startStream`).
6. **Sahifadan chiqishda** `stopStream()` chaqiring (`beforeunload` / unmount) — aks holda MiniPC kamera va mikrofonni band qilib turadi.
7. **STUN/TURN.** Hozir faqat Google STUN. Mobil tarmoq/korporativ NAT ortida ulanish bo'lmasa, TURN server kerak bo'ladi (MiniPC tomonda `ICE_SERVERS`, `ICE_USERNAME`, `ICE_CREDENTIAL` env o'zgaruvchilari, frontendda `iceServers` — ikkalasi mos bo'lishi kerak).
8. **HTTPS.** WebRTC qabul qilish uchun sahifa HTTPS (yoki `localhost`) da bo'lishi shart emas, lekin `wss://` gateway uchun mixed-content xatosidan qochish maqsadida HTTPS tavsiya etiladi.
9. **Autoplay.** Ovoz faqat foydalanuvchi bosqichidan keyin (`click`) yoqilishi mumkin.
10. **Lokal servis (8787).** `http://127.0.0.1:8787/token` va `/info` faqat MiniPC ichida ishlaydi; production frontend token va `serialNumber` ni o'z backendidan olishi kerak.

---

## 10. Tezkor tekshiruv (testlash)

1. MiniPC da servisni ishga tushiring: `python app.py` — logda `MiniPC Session ID` (u `Serial Number` bilan bir xil bo'ladi) chiqadi.
2. `web_test.html` ni brauzerda oching, token + serial kiriting, `miniSid` ga ham **serial ni** kiriting.
3. «WS & STOMP Ulanish» → «START LIVE STREAM».
4. Muammo bo'lsa brauzer konsoli va Python logini solishtiring: `[SIGNAL IN] Type: START_STREAM` chiqmasa — topic yoki `miniSid` noto'g'ri.
