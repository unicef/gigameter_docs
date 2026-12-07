# Насби backend

Backend-и Giga Meter-ро бо якчанд усул ҷорӣ кардан мумкин аст. Ин роҳнамо танзими стандартиро бо Node.js шарҳ медиҳад. Барои Docker ба саҳифаи [Танзими Docker](tanzimi-docker.md) нигаред. Махзани коди манбаъ (repository): [unicef/giga-meter-backend](https://github.com/unicef/giga-meter-backend).

{% hint style="warning" %}
**Иҷозатномаи AGPL-3.0**

Backend-и Giga Meter тибқи иҷозатномаи AGPL-3.0 паҳн карда мешавад. Барои ҳар касе, ки онро мустақилона ҷойгир мекунад, се банди иҷозатнома амал мекунад:

* **Дастрасӣ ба коди манбаъ** — корбароне, ки нармафзорро боргирӣ карда, мустақилона ҷойгир мекунанд, ҳуқуқ доранд коди манбаи пурраи мувофиқро гиранд.
* **Банди ҳамкорӣ тавассути шабака** — агар шумо нармафзорро тағйир дода, версияи онро барои истифодаи дигарон тавассути шабака ҷойгир кунед, бояд коди манбаи тағйирдодаи худро ба ҳамон корбарон дастрас намоед.
* **Озодии тағйир додан ва паҳн кардан** — пас аз боргирӣ ва ҷойгиркунии мустақил, шумо метавонед нармафзорро озодона тағйир диҳед ва паҳн кунед, ба шарте ки талаботи AGPL-3.0-ро риоя намоед.

Матни пурраи иҷозатнома: [gnu.org/licenses/agpl-3.0.en.html](https://www.gnu.org/licenses/agpl-3.0.en.html)
{% endhint %}

Барои муҳити корӣ (production) платформаи тавсияшаванда Linux аст. Backend барои таҳияи маҳаллӣ дар Windows ва macOS низ кор мекунад, аммо дар ин низомҳои амалиётӣ дар муҳити корӣ санҷида нашудааст.

***

### Талабот

Backend худ ба таҷҳизот талаботи ҳадди ақал дорад. Сарбории асосӣ ба дархостҳои пойгоҳи маълумот рост меояд, ки бо афзоиши ҳаҷми андозагириҳо зиёд мешавад. Барои мушаххасоти серверҳо ба саҳифаи [Талабот ба инфрасохтор](talabot-ba-infrasokhtor.md) нигаред.

Пеш аз оғоз, мавҷуд будани инҳоро тасдиқ кунед:

* **Node.js** версияи 20 ё навтар
* **PostgreSQL** версияи 15 ё навтар
* **Git**
* Ubuntu 22.04 тавсия дода мешавад (ҳадди ақал Ubuntu 18.04)

***

### Қадами 1 — Нусхабардории махзан

```bash
git clone https://github.com/unicef/giga-meter-backend.git
cd giga-meter-backend
```

Сипас вобастагиҳо (dependencies)-ро насб кунед:

```bash
npm install
```

***

### Қадами 2 — Танзими тағйирёбандаҳои муҳит

Дар решаи лоиҳа файли `.env`-ро бо тағйирёбандаҳои зерин эҷод кунед:

| Тағйирёбанда | Тавсиф |
|---|---|
| `DATABASE_URL` | Сатри пайвастшавӣ ба PostgreSQL, масалан `postgresql://username:password@localhost:5432/pcdc?schema=public` |
| `USE_AUTH` | Агар API-ҳо бояд аутентификатсияро талаб кунанд, қимати `"true"`-ро муқаррар кунед; барои дастрасии кушода ҳангоми санҷиш `"false"` |
| `PROJECT_CONNECT_SERVICE_URL` | Суроғаи асосии (base URL) API-и хидмати Giga Maps, ки барои аутентификатсия истифода мешавад |
| `DAILY_CHECK_APP_API_CODE` | Рамзи API барои барномаи санҷиши ҳаррӯза (daily check app), ки ҳангоми муроҷиат ба API-и хидмати Giga Maps истифода мешавад. Қимати намунавӣ `DAILY_CHECK_APP` аст |
| `PCDC_APP_DOWNLOAD_URL` | Суроғаи боргирии версияи охирини барномаи Windows |
| `SENTRY_DSN` | (Ихтиёрӣ) DSN-и Sentry барои пайгирии хатоҳо |

{% hint style="info" %}
`PROJECT_CONNECT_SERVICE_URL` ва `DAILY_CHECK_APP_API_CODE` танҳо дар сурате заруранд, ки шумо мехоҳед аутентификатсияи дарунсохти Giga Meter-ро истифода баред (`USE_AUTH="true"`).
{% endhint %}

Намунаи пурраи файли `.env`:

```
DATABASE_URL="postgresql://username:password@localhost:5432/pcdc?schema=public"
USE_AUTH="true"
PROJECT_CONNECT_SERVICE_URL="https://your-giga-maps-service-url"
DAILY_CHECK_APP_API_CODE="DAILY_CHECK_APP"
PCDC_APP_DOWNLOAD_URL="https://your-windows-app-download-url"
SENTRY_DSN="your-sentry-dsn"
```

***

### Қадами 3 — Танзими пойгоҳи маълумот

Пас аз муқаррар кардани `DATABASE_URL`, муштарии Prisma (Prisma client)-ро тавлид кунед. Ин фармонро **дар дохили ҷузвдони `src/prisma`** иҷро кунед:

```bash
npx prisma generate
```

***

### Қадами 4 — Иҷрои миграцияҳои пойгоҳи маълумот

Ба файли `prisma.schema` (дар дохили `src/prisma` ҷойгир аст) тағйироти заруриро ворид кунед ва сипас миграцияҳо (migrations)-ро иҷро намоед. Ин фармонро **дар дохили ҷузвдони `src/prisma`** иҷро кунед:

```bash
npx prisma migrate dev
```

***

### Қадами 5 — Оғоз кардани сервер

Аз решаи лоиҳа:

```bash
npm run start
```

Барнома дар суроғаи `http://localhost:3000/` кор мекунад. Swagger UI дар суроғаи `/api` дастрас аст. Барои дидани рӯйхати ҳамаи масирҳои API ба `/api/all` гузаред.

***

### Аутентификатсия

Барои фаъол кардани аутентификатсия дар файли `.env` қимати `USE_AUTH="true"`-ро муқаррар кунед:

```
USE_AUTH="true"
```

Аутентификатсияи пешфарз дархостҳоро тавассути API-и хидмати Giga Maps бо истифода аз калиди тавлидшудаи API тасдиқ мекунад. Татбиқи он дар файли [`auth.guard.ts`](https://github.com/unicef/giga-meter-backend/blob/58861714ffa21c4eff1ca8ec5e629aba16594dec/src/auth/auth.guard.ts#L15) ҷойгир аст.

Барои истифодаи аутентификатсияи худ — масалан, барои ҳамгироӣ бо низоми давлатии тасдиқи ҳувият — мантиқи файли `auth.guard.ts`-ро тағйир диҳед. Барои намунаҳои татбиқ ба [ҳуҷҷатгузории аутентификатсияи NestJS](https://docs.nestjs.com/security/authentication#implementing-the-authentication-guard) муроҷиат кунед.

***

→ [Танзими Docker](tanzimi-docker.md) — усули алтернативии ҷорисозӣ бо истифода аз Docker\
→ [Талабот ба инфрасохтор](talabot-ba-infrasokhtor.md) — мушаххасоти серверҳо\
→ [Санҷиши воҳидӣ](san-ishi-vo-id.md) — санҷидани танзимот пеш аз оғози истифода
