# Rimfrost 1.4 — Sammanfattning av förändringar för utvecklare

---

## Ramverksversioner

| Ramverk | Gammal version | Ny version |
|---------|---------------|------------|
| `rimfrost-framework-regel-manuell` | 1.6.4 | 1.7.0 |
| `rimfrost-framework-regel-komplettering` | 0.4.4 | 0.5.0 |
| `rimfrost-framework-regel-kommunicering` | 0.1.4 | 0.2.0 |
| `rimfrost-framework-regel-maskinell` | 1.2.3 | 1.3.0 |
| `rimfrost-framework-regel` (testberoende) | 1.7.0 | 1.7.1 |
| `rimfrost-framework-regel-asyncapi` | 1.2.3 | 1.3.1 |
| `rimfrost-framework-regel-oul` | — | 0.4.0 |
| `rimfrost-framework-process` | 2.1.1 | 2.2.0 |

---

## Breaking changes

### 1. `handlaggningInstanceBaseUrl` skickas nu per anrop (`rimfrost-framework-handlaggning-adapter` 2.0.0)

Regelimplementationen behöver inte ändra någon Java-kod — det räcker med att uppgradera ramverksversioner enligt avsnittet *Ramverksversioner*.

**Bakgrund**: Tidigare konfigurerades URL:en till handläggningsinstansen i varje regeltjänsts `application.properties` och lästes statiskt av regelramverket internt via `HandlaggningAdapter`. Nu konfigureras URL:en i stället i processtjänsten och skickas med som argument i varje Kafka-förfrågan, vilket möjliggör att en enda instans av en regeltjänst kan betjäna flera handläggningsinstanser parallellt.

### 2. Databasschemamigration krävs (manuell, komplettering och kommunicering)

Regelramverken för manuell, komplettering och kommunicering lagrar `handlaggningInstanceBaseUrl` i den lokala `*_common_data`-tabellen (via `rimfrost-framework-regel-oul`, se avsnittet *Ramverksversioner*). Implementationer av dessa regeltyper måste lägga till ett migrationsscript som nästa i sekvensen, t.ex. `V005__add_handlaggning_instance_base_url_common_data_table.sql`:

```sql
ALTER TABLE <regelnamn>_common_data
    ADD COLUMN handlaggning_instance_base_url VARCHAR NOT NULL DEFAULT '';
```

> **Maskinell** behöver ingen migration — maskinell har ingen `common_data`-tabell.

### 3. Testhjälpklass: `RegelKafkaConnector.sendRegelRequest()`

Signaturen har ändrats — `handlaggningInstanceBaseUrl` är nu ett obligatoriskt första argument:

```java
// Före
RegelKafkaConnector.sendRegelRequest(handlaggningId);

// Efter
RegelKafkaConnector.sendRegelRequest("http://handlaggning-instance", handlaggningId);
```

Uppdatera alla testers anrop till `sendRegelRequest()`.

### 4. BPMN-ändringar i processer

Processen äger URL:en till handläggningsinstansen och ansvarar för att läsa den från konfiguration och göra den tillgänglig som processvariabel.

**Lägg till i `application.properties`:**

```properties
handlaggning.instance.base-url=https://handlaggning.example.com
```

**Lägg till `handlaggningInstanceBaseUrl` som processvariabel i BPMN**, och sätt värdet via ett `onExit-script` på starteventet (se bild):

![onExit-script på starteventet](images/migration-guide-1_4-on-exit-script.png)

**Lägg till `handlaggningInstanceBaseUrl` som data input** på varje service task som anropar `createRegelRequest()` via Data mapping. Öppna service tasken, klicka på Data mapping och lägg till `handlaggningInstanceBaseUrl` som input av typen `String` med källvariabeln `handlaggningInstanceBaseUrl` (se bild):

![Data mapping för Create Request](images/migration-guide-1_4-data-mapping.png)

### 5. BPMN-ändringar i subprocesser

Subprocesser äger inte URL:en — de tar emot `handlaggningInstanceBaseUrl` som en processvariabel från den anropande processen och propagerar den vidare till sina service tasks.

**Lägg till `handlaggningInstanceBaseUrl` som processvariabel** i BPMN-filen (ingen konfiguration eller Java-kod krävs).

**Lägg till `handlaggningInstanceBaseUrl` som data input** på varje service task som anropar `createRegelRequest()` via Data mapping — samma mönster och screenshot som för processer ovan.

---

## Konfigurationsöversikt

| Tjänst | Egenskap | Default | Notering |
|--------|----------|---------|---------|
| Processtjänst | `handlaggning.instance.base-url` | (inget) | URL till handläggningsinstansen; läses i BPMN via `ConfigProvider` och sätts som processvariabel |

---

## Checklista för regelutvecklare

### Manuell, komplettering och kommunicering

- [ ] Uppdatera ramverksversionen i `pom.xml` enligt avsnittet *Ramverksversioner*
- [ ] Uppdatera `rimfrost-framework-regel` testberoende enligt avsnittet *Ramverksversioner*
- [ ] Lägg till databasmigrationsscript för `handlaggning_instance_base_url` i `*_common_data`-tabellen
- [ ] Uppdatera testers anrop till `RegelKafkaConnector.sendRegelRequest()` — lägg till `handlaggningInstanceBaseUrl` som första argument

### Maskinell

- [ ] Uppdatera ramverksversionen i `pom.xml` enligt avsnittet *Ramverksversioner*
- [ ] Uppdatera `rimfrost-framework-regel` testberoende enligt avsnittet *Ramverksversioner*
- [ ] Uppdatera testers anrop till `RegelKafkaConnector.sendRegelRequest()` — lägg till `handlaggningInstanceBaseUrl` som första argument

## Checklista för processutvecklare

- [ ] Uppdatera `rimfrost-framework-process` i `pom.xml` enligt avsnittet *Ramverksversioner*
- [ ] Lägg till `handlaggning.instance.base-url` i `application.properties`
- [ ] Lägg till `handlaggningInstanceBaseUrl` som processvariabel i BPMN och sätt värdet via `onExit-script` på starteventet
- [ ] Lägg till `handlaggningInstanceBaseUrl` som data input på varje service task som anropar `createRegelRequest()`

## Checklista för subprocessutvecklare

- [ ] Uppdatera `rimfrost-framework-regel-asyncapi` i `pom.xml` enligt avsnittet *Ramverksversioner*
- [ ] Uppdatera `rimfrost-framework-process` i `pom.xml` enligt avsnittet *Ramverksversioner*
- [ ] Lägg till `handlaggningInstanceBaseUrl` som processvariabel i BPMN
- [ ] Lägg till `handlaggningInstanceBaseUrl` som data input på varje service task som anropar `createRegelRequest()`
