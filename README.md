# MESA CAC-Score Reference Value Tool

Detta verktyg är en oberoende implementation av referensvärden för koronarkalk (CAC) baserat på data från **Multi-Ethnic Study of Atherosclerosis (MESA)**. 

## Vetenskaplig bakgrund
MESA är en prospektiv kohortstudie som startade 2000 med syftet att undersöka subklinisk kardiovaskulär sjukdom. Studien omfattar 6 814 män och kvinnor som vid studiestart var fria från klinisk hjärt-kärlsjukdom.

### Studiepopulation
Kohorten är unikt diversifierad och inkluderar fyra etniska grupper:
* Kaukasier
* Afroamerikaner
* Hispanics
* Kinesisk-amerikaner

### Statistisk metodik
Verktyget beräknar ålders-, köns- och etnicitetsspecifika percentiler för Agatston-score. Beräkningarna följer den metodik som beskrivs av *McClelland et al. (Circulation, 2006)*:
1.  **Sannolikhet för prevalens (CAC > 0):** Beräknas via logistisk regression.
2.  **Percentilfördelning:** För individer med påvisat kalk används en log-normal fördelning för att estimera exakt percentilplacering.

## Teknisk arkitektur
* **Frontend:** HTML5/CSS3.
* **Logik:** Klientbaserad JavaScript (ingen data skickas till extern server, vilket säkerställer integritet enligt GDPR).
* **Deployment:** Cloudflare Pages med automatisk Continuous Integration (CI) via GitHub.

## Referenser
* McClelland RL, et al. *Distribution of Coronary Artery Calcium by Race, Gender, and Age: Results from the Multi-Ethnic Study of Atherosclerosis (MESA)*. Circulation. 2006;113(1):30-37.
* MESA Officiell webbplats: [https://mesa-nhlbi.org](https://mesa-nhlbi.org)

## Disclaimer
Detta verktyg är avsett för kliniskt forskningsstöd och utbildningsändamål. Det utgör inte medicinsk rådgivning och ersätter inte en läkares professionella bedömning.
