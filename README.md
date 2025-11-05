# SQL Verkoopanalyse

## Samenvatting
In dit project onderzoeken we hoe klanten zich gedragen in een webshop:
wie het meest kopen, wie afhaken, en hoe we meer omzet kunnen halen uit bestaande klanten.

## Vragen die we willen beantwoorden
1. **Klantsegmentatie:** Wie zijn onze meest waardevolle klanten?  
2. **Cohortenanalyse:** Hoe genereren verschillende klantgroepen inkomsten?  
3. **Retentieanalyse:** Welke klanten hebben recent geen aankoop meer gedaan?

## Hoe we te werk gingen

### 1. Klantgroepen (Segmentatie)
- We verdeelden klanten in drie groepen op basis van hun totale aankopen:
  - **Hoog segment:** klanten die veel uitgeven  
  - **Midden segment:** klanten die gemiddeld uitgeven  
  - **Laag segment:** klanten die weinig kopen  
- Daarna berekenden we hoeveel omzet elke groep samen maakte.  

🖥️ **Query:** [1_klantengroep_segmentatie.sql](1_customer_segmentation.sql)

📈 **Grafiek:** ![customer_segmentation](images/1_customer_segementation.png)

📊 **Belangrijkste bevindingen:**
- Hoog segment (25% van de klanten) zorgt voor **66% van alle omzet** ($135,4 mln).  
- Middensegment (50% van de klanten) zorgt voor **32% van de omzet** ($66,6 mln).  
- Laag segment (25% van de klanten) zorgt voor **2% van de omzet** ($4,3 mln).  

💡 **Inzichten voor het bedrijf:**
- **Hoog segment (66% omzet):** Start een premium lidmaatschapsprogramma voor 12.372 VIP-klanten; verlies van één klant heeft grote impact.  
- **Midden segment (32% omzet):** Creëer doorgroeipaden via gepersonaliseerde promoties — omzetpotentieel van $66,6M → $135,4M.  
- **Laag segment (2% omzet):** Ontwerp heractivatiecampagnes en prijsgevoelige acties om aankoopfrequentie te verhogen.



### 2. Cohortanalyse (Vergelijking van klantgroepen per jaar)
- We keken per jaar naar klanten die hun **eerste aankoop** deden.  
- We vergeleken hoeveel geld elke groep daarna uitgaf.  
- Zo konden we zien of klanten die later begonnen meer of minder waard zijn.  

🖥️ **Query:** [2_cohort_analyse](2_cohort_analysis.sql)

📈 **Grafiek:** ![Cohortanalyse](images/2_cohort_analysis.png) 

📊 **Belangrijkste bevindingen:**
- Klanten die later begonnen (2022–2024) geven gemiddeld **minder geld uit**.  
- Oudere klanten (zoals 2016–2019) deden het beter.  
- De totale omzet stijgt wel, maar dat komt vooral doordat er meer klanten zijn, niet omdat elke klant meer uitgeeft.  

💡 **Inzichten voor het bedrijf:**
- Klanten leveren gemiddeld minder op. Dat moeten we verder onderzoeken.  
- In 2023 kwamen er minder nieuwe klanten bij — dat is een waarschuwing.  
- Minder nieuwe klanten én lagere klantwaarde kan op termijn zorgen voor minder winst.


### 3. Klantretentie (Behouden van klanten)
🖥️ **Query:** [3_klantbehoud_analyse.sql](3_retention_analysis.sql)

- We bekeken welke klanten dreigen te stoppen met kopen.  
- We analyseerden wanneer ze voor het laatst iets kochten.  
- We berekenden hoeveel klanten na verloop van tijd afhaken.  

📈 **Grafiek:** ![retention_analysis](images/3_customer_churn_cohort_year.png)

📊 **Belangrijkste bevindingen:**
- Ongeveer **90% van de klanten stopt** na 2–3 jaar.  
- Slechts **8–10% van de klanten blijft** kopen.  
- Nieuwe klanten (2022–2023) laten hetzelfde patroon zien.  

💡 **Inzichten voor het bedrijf:**
- We moeten klanten beter vasthouden in de eerste 1–2 jaar met kortingen, loyaliteitsprogramma’s of persoonlijke aanbiedingen.  
- Richt je op het **terugwinnen van waardevolle klanten** die gestopt zijn — dat levert vaak meer op.  
- Gebruik waarschuwingen of meldingen om te zien welke klanten dreigen af te haken en stuur ze een herinnering of actie.

## Wat het bedrijf kan doen

### Klantwaarde verbeteren
- Start een **VIP-programma** voor de 12.000 belangrijkste klanten.  
- Bied gepersonaliseerde aanbiedingen aan voor klanten uit het middensegment.  
- Gebruik acties voor klanten die weinig kopen om hen vaker te laten bestellen.  

### Klantgroepen verbeteren
- Richt heractivatiecampagnes op klanten van **2022–2024**.  
- Bied **loyaliteits- of abonnementsprogramma’s** aan om inkomsten stabiel te houden.  
- Gebruik de aanpak van succesvolle groepen uit **2016–2018** voor nieuwe klanten.  

### Klantbehoud versterken
- Focus op de **eerste 1–2 jaar** van de klantrelatie.  
- Gebruik **'win-back' campagnes** om waardevolle klanten terug te halen.  
- Bouw een soort **waarschuwingssysteem** om vroeg te zien wie dreigt te stoppen met kopen.  

## Technische details
- **Database:** PostgreSQL  
- **Tools:** PostgreSQL, DBeaver, pgAdmin  
- **Visualisatie:** ChatGPT  
