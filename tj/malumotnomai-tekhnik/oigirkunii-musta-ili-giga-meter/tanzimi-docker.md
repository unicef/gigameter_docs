# Танзими Docker

Docker усули алтернативии иҷро кардани backend-и Giga Meter аст, ки бе насби бевоситаи Node.js ва PostgreSQL дар сервери асосӣ (host) имконпазир мегардад.

{% hint style="warning" %}
Танзимоти Docker барои Giga Meter аз ҷониби ҷомеаи таҳиягарон пешниҳод шудааст ва аз ҷониби Giga **расман дастгирӣ намешавад**. Giga ислоҳи хатоҳо ва беҳтар кардани ҳуҷҷатгузориро қабул мекунад, аммо мутобиқатро кафолат намедиҳад ва барои ҷорисозиҳо дар асоси Docker дастгирӣ пешниҳод намекунад. Истифода бо масъулияти худи шумо.
{% endhint %}

***

### Шартҳои зарурӣ

* Docker дар сервери асосӣ насб шудааст
* Docker Compose (`docker compose` бе нимтире — стандарти кунунӣ тибқи тавсияҳои расмии Docker)

***

### Сохтани тасвир

Дар махзани коди манбаъ (repository) файли [Dockerfile](https://github.com/unicef/giga-meter-backend/blob/58861714ffa21c4eff1ca8ec5e629aba16594dec/Dockerfile) мавҷуд аст. Тасвири Docker (image)-ро бо фармони зерин созед:

```bash
docker build -f Dockerfile -t repo:tag .
```

Ба ҷои `repo:tag` ном ва теги (tag) дилхоҳи тасвирро ворид кунед.

***

### Иҷро кардани контейнер

Барнома дар порти 3000 кор мекунад. Тағйирёбандаҳои муҳитро бо параметрҳои `-e` интиқол диҳед:

```bash
docker run -d -p 3000:3000 \
  -e DATABASE_URL="postgresql://username:password@localhost:5432/pcdc?schema=public" \
  -e DAILY_CHECK_APP_API_CODE="DAILY_CHECK_APP" \
  -e USE_AUTH="true" \
  -e PROJECT_CONNECT_SERVICE_URL="https://your-giga-maps-service-url" \
  -e PCDC_APP_DOWNLOAD_URL="https://your-windows-app-download-url" \
  repo:tag
```

Параметри `-d` контейнерро дар пасзамина иҷро мекунад. Backend дар суроғаи `http://localhost:3000/` дастрас хоҳад буд. Барои тавсифи ҳамаи тағйирёбандаҳои муҳит ба саҳифаи [Насби backend](nasbi-backend.md) нигаред.

***

→ [Насби backend](nasbi-backend.md) — танзими стандартӣ (бе Docker)\
→ [Санҷиши воҳидӣ](san-ishi-vo-id.md) — санҷидани дурустии ҷорисозӣ
