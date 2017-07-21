# Home
# Úvod
Tento dokument slouží jako dokumentace k projektu "IT Trainee". Je zde popsán buisness problém a zároveň návrh a architektura řešení. Dokument je rozdělen do několika kapitol, podle standardního procesu vývoje, kdy se na začátku projektu shromáždí požadavky od zadavatele (referenta) a rozdělí se podle FURPS+. Následně se požadavky předají analytikovi, který povede technologicky nezávislou analýzu „High-level“ pohled na dané řešení, zjistí integrační dopady a navrhne rozdělení aplikace do logických celků z pohledu business problému. Následně si analýzu převezme software architekt, který zajistí rozpad analýzy do jednotlivých celků, stanoví hlavní rozdělení aplikace z pohledu technologií a určí pomocí kterých technologiích (pokud nebylo zadáno již v požadavcích) se bude projekt realizovat. Následně jsou popsány implementační kroky a případně popsány nestandardní způsoby implementace. Nakonec bude popsán krok testování a nasazení. 
# Požadavky
## FURPS+
Functionality

Požadavky na funkcionalitu.
* Přihlašován uživatelů
* Odhlašován uživatelů
* Změna údajů uživatele

Usability

Požadavky na použitelnost.
* Jedná se o základní eshop, takže hlavním požadavkem je jednoduchost používání. Z pohledu architektury je požadováno, aby bylo řešení snadno rozšiřitelné, jelikož se plánuje v budoucnu eshop rozšířit o další funkčnosti.

Reliability

Požadavky na spolehlivost.
* Eshop musí splňovat požadavky na dostupnost SLA 99.5%.

Performance

Požadavky na výkon.
* Eshop musí být schopen odbavit alespoň 10 klientů najednou.

Supportability

Požadavky na spravovatelnost.
* Eshop nemusí být lehce spravovatelný, není tedy zapotřebí žádný admin modul.

Plus

Další požadavky.
* Eshop nesmí vybočovat od zaběhnutých standardů pro eshopy. Není tedy žádoucí snažit se vymyslet převratnou variantu eshopu (kulatá varianta ... etc.), ale použít standardní komponenty. (Výpis, detail ... etc.)

# Analýza
Ve fázi analýzy se převádí business požadavky od zadavatele do ucelené formy v podobě UML diagramů. Objekty/Entity vytvořené ve fázi analýzy by měli být nezávislé na použitých technologiích. Jedná se tedy o návrh z pohledu analytika, rozpad dopadů na integraci s okolím a definováních základních entit pro splnění požadavků. 

### Třívrstvá a modulární architektura
Aplikace bude rozdělena dle třívrstvé architektury. **Prezentační vrstva**, která bude obsahovat webové projekty potřebné pro splnění požadavků. Webová aplikace bude zastupovat Web pro uživatele. Business vrstva bude obsahovat aplikační logiku a databázová vrstva bude zajišťovat přístup k datům. Abychom splnili požadavek na snadnou rozšiřitelnost, identifikujeme hlavní rozdělení entit a tyto entity pak přiřadíme do jednotlivých modulů. Pro tento projekt je rozdělení následující. První skupinou jsou objekty vztahující se k produktu. Typicky obrázky produktu, přiřazení do kategorií a ostatní. Všechny tyto objekty přiřadíme do modulu „Catalog“. Jelikož k uživatelům chceme evidovat ještě další vlastnosti, potřebujeme také modul „UserProfile“, ve kterém tyto dotatečné informace k uživateli budeme evidovat. Posledním modulem jsou „Configuration“, ve kterém jsou uloženy všechny potřebné konfigurace, ke splnění požadavků zadavatele. 

# Návrh
Ve fázi designu se přebírají návrhy z přechozí fáze a doplňují se konkrétní parametry pro zvolené technologie (datové typy, typy objektů, návrhové vzory … atd.). Jedná se tedy o návrh z pohledu Software Architect (SA). 
## Definované technologie
* AspNet Core MVC 1.0.0 
* MSSQL Server
## Alza.Core.Identity
Projekt obsahuje přepsané nebo upravené vlastnosti původní knihovny AspNet.Core.Identity. Níže jsou uvedeny základní entity, které jsou v projektu. Tento projekt řeší nedostatky původní knihovny, kdy pro volání databázových objektů je použit EntityFramework namísto Stored Procedures. V požadavcích však máme zadáno, že musíme použít Stored Procedures, a to řeší tato knihovna. 

# Implementace
DOPLNIT