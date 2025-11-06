# SQL Verkoopanalyse

## Samenvatting
Analyse van klantgedrag, retentie en levenslange waarde (Lifetime Value) voor een e-commercebedrijf, met als doel de klantbehoud te verbeteren en de omzet te maximaliseren.

## Vragen die we willen beantwoorden
1. **Klantsegmentatie-analyse:** Wie zijn onze meest waardevolle klanten?  
2. **Instapjaar-analyse (Cohortanalyse):** Hoe genereren verschillende klantgroepen inkomsten?  
3. **Retentie-analyse:** Welke klanten hebben recent geen aankoop meer gedaan?

## Hoe we te werk gingen

### 1. Klantsegmentatie-analyse
- Klanten werden gecategoriseerd op basis van hun totale levenslange waarde (LTV).
- Indeling in High, Mid en Low Value-segmenten.
- Berekening van kerncijfers zoals totale omzet.

🖥️ **Query:** [1_klantengroep_segmentatie.sql](1_customer_segmentation.sql)

📈 **Grafiek:** ![customer_segmentation](images/1_customer_segmentation.png)

📊 **Belangrijkste bevindingen:**
- Hoog segment (25% van de klanten) genereert **66% van alle omzet** ($135,4 mln).  
- Middensegment (50% van de klanten) zorgt voor **32% van de omzet** ($66,6 mln).  
- Laag segment (25% van de klanten) draagt slechts bij tot **2% van de omzet** ($4,3 mln).  

💡 **Inzichten voor het bedrijf:**
- **Hoog segment (66% omzet):** Start een premium lidmaatschapsprogramma voor 12.372 VIP-klanten. Het verlies van één klant in dit segment heeft grote impact.  
- **Midden segment (32% omzet):** Creëer doorgroeipaden via gepersonaliseerde promoties (potentiële omzetgroei $66,6M → $135,4M)
- **Laag segment (2% omzet):** Ontwerp heractivatiecampagnes en prijsgevoelige acties om aankoopfrequentie te verhogen.



### 2. Instapjaar-analyse (Cohortanalyse)

- Opvolging van omzet en aantal klanten per instapjaar (eerste aankoopjaar).
- Analyse van klantretentie (behoud) per groep.

🖥️ **Query:** [2_cohort_analyse](2_cohort_analysis.sql)

📈 **Grafiek:** ![Cohortanalyse](images/2_cohort_analysis.png) 

📊 **Belangrijkste bevindingen:**
- De gemiddelde omzet per klant daalt duidelijk over de jaren heen. 
- Klantengroepen van 2022–2024 presteren consequent slechter dan eerdere groepen.
- Hoewel de totale omzet stijgt, komt dit door meer klanten, niet door hogere klantwaarde. 

💡 **Inzichten voor het bedrijf:**
- De waarde die per klant wordt gehaald, daalt structureel en vereist verder onderzoek. 
- In 2023 was er een merkbare daling in nieuwe klanten. 
- Met een lagere Lifetime Value (LTV) én minder nieuwe klanten is er een risico op omzetdaling.


### 3. Klantretentie-analyse

- Identificeerde klanten met risico op afhaken.  
- Analyseerde aankoopgedrag van terugkerende klanten.  
- Berekening van verschillende klantbehoudsindicatoren om te meten hoeveel klanten na hun eerste aankoop terugkeerden.

🖥️ **Query:** [3_klantbehoud_analyse.sql](3_retention_analysis.sql)

📈 **Grafiek:** ![retention_analysis](images/3_customer_churn_cohort_year.png)

📊 **Belangrijkste bevindingen:**
- Retentiegraad stabiliseert rond 90% uitstroom na 2–3 jaar.  
- Retentiecijfers blijven laag (8–10%) voor alle jaren → structureel probleem.
- Nieuwere klantengroepen (2022–2023) volgen dezelfde uitstroomtrend.

💡 **Inzichten voor het bedrijf:**
- Versterk de betrokkenheid in de eerste 1–2 jaar met onboarding, loyaliteitsbeloningen en gepersonaliseerde aanbiedingen. 
- Heractiveer waardevolle, verloren klanten via gerichte “win-back”-campagnes. 
- Ontwikkel voorspellende modellen om klanten met uitstroomrisico tijdig te benaderen.

## Wat het bedrijf kan doen

### Optimalisatie klantwaarde (segmentatie)
- Lanceer VIP-programma voor 12.372 high-value klanten (66% omzet).  
- Ontwikkel gepersonaliseerde doorgroeipaden voor het middensegment ($66,6M → $135,4M potentieel). 
- Gebruik prijsgevoelige promoties voor low-value klanten om aankoopfrequentie te verhogen. 

### Instapjaarstrategie (omzet per klantengroep)
- Richt heractivatiecampagnes op klanten van **2022–2024**.  
- Introduceren van **loyaliteits- of abonnementsprogramma’s** om omzet stabiel te houden.  
- Gebruik de aanpak van succesvolle groepen uit **2016–2018** voor nieuwe klanten.  

### Klantbehoud versterken
- Focus op de **eerste 1–2 jaar** van de klantrelatie.  
- Focus op het terugwinnen van waardevolle klanten i.p.v. brede retentieacties
- Zet proactieve signalen in om klanten met uitstroomrisico vroeg te detecteren. 

## Technische details
- Database: PostgreSQL
- Tools: PostgreSQL, VSCode, DBeaver, PGAdmin
- Visualisatie: ChatGPT
- Dataset: Contoso
