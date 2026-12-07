# Танзими барномаи Windows

Ин қадами ихтиёрӣ барои сохтан ва паҳн кардани версияи худи барномаи Giga Meter барои Windows пешбинӣ шудааст. Чунин версия ба backend-и мустақилона ҷойгиркардаи шумо пайваст мешавад ва бо тамғаи (branding) ҷорисозии шумо ороиш дода мешавад.

{% hint style="info" %}
Агар шумо файли насбкунандаи стандартиро, ки Giga аз сомонаи [meter.giga.global](https://meter.giga.global/) паҳн мекунад, истифода баред, ин саҳифаро нодида гиред.
{% endhint %}

Махзани коди манбаъ (repository): [unicef/project-connect-daily-check-app](https://github.com/unicef/project-connect-daily-check-app). Барнома бо истифода аз Angular, Ionic, Capacitor ва Electron сохта шудааст.

***

### Талабот

* Дастгоҳ бо Windows 10 ё версияи навтар — беҳтараш дастгоҳе, ки доимо ва танҳо ба пайвасти интернети мактаб пайваст аст
* Node.js дар компютере, ки барнома дар он сохта мешавад, насб шуда бошад

***

### Қадами 1 — Насби вобастагиҳо

Пас аз нусхабардории махзан:

```bash
npm install
```

***

### Қадами 2 — Танзими тамғаи барнома

Ҳамаи танзимоти тамға дар файли `src/environments/environment.ts` ҷойгиранд. Онҳоро пеш аз сохтани барнома муқаррар кунед.

**Номи барнома**

```typescript
appName: 'Giga Meter'
```

**Пасванди номи барнома** (ихтиёрӣ — дар сарлавҳаи барнома бо ранги кабуд нишон дода мешавад)

```typescript
appNameSuffix: 'Daily Check'
```

**Тавсифи экрани «Асосӣ»**

Хосияти `title2`-ро дар объекти `home` дар дохили ҳар як файли забон (`en.json`, `fr.json`, `es.json` ва ғайра) навсозӣ кунед.

**Менюи «Дар бораи барнома»**

```typescript
showAboutMenu: false  // hide the menu item
showAboutMenu: true   // show it; customise content in app.component.html (menuId="fourth")
```

***

### Қадами 3 — Сохтани барнома (build)

Барои таҳия:

```bash
ionic build
```

Барои муҳити корӣ (production):

```bash
ionic build --prod
```

***

### Қадами 4 — Интиқоли барномаи сохташуда ба Electron

```bash
npx cap sync @capacitor-community/electron
```

***

### Қадами 5 — Гузариш ба ҷузвдони Electron

```bash
cd .\electron\
```

***

### Қадами 6 — Сохтани файли насбкунандаи Windows

```bash
npm run electron:make
```

Натиҷа (файли `.exe` ё `.msi`) дар ҷузвдони `/electron/dist/` эҷод мешавад.

***

### Санҷиш бе сохтани барнома

Барои иҷро кардани барнома дар браузер ҳангоми таҳия:

```bash
ionic serve
```

Барои иҷро кардани барномаи мизи корӣ бе эҷоди файли насбкунанда:

```bash
npm run electron:start-live
```

***

→ [Насби backend](nasbi-backend.md) — аввал backend-ро танзим кунед\
→ [Санҷиши воҳидӣ](san-ishi-vo-id.md) — санҷидани дурустии тамоми танзимот
