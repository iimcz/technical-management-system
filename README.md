# Systém pro technickou správu
Dokumentace výsledku typu R v projektu NAKI III - Systém pro technickou správu (DR-SW-01-2026). 

Systém pro technickou správu (STS) je softwarový komplex tvořený komponentami implementovanými v jazycích C\#, Typescript a Python. 
STS je tvoří dvě části \- Řídící modul a AI modul. Jejich účelem je zajišťovat a řídit procesy vedoucí ke zpřístupnění archivované    
počítačové hry uživatelům v roli badatele.  Mezi hlavní odpovědnosti STS patří příprava hry pro spuštění, zpracování dat pro badatele 
a správa uživatelských rolí a práv. První typ znamená zajistit identifikaci archivované hry a odpovídajícího běhového prostředí 
a předání Emulačnímu a prezentačnímu centru (jiná část celého ekosystému). Druhý typ odpovídá analýze paratextů a metadat a jejich 
zpřístupnění. Třetí typ řeší správu rolí a identifikaci uživatelů. V oblasti zpracování, analýzy a identifikace dat STS využívá 
AI modely (OCR model, Embedding model a LLM) za účelem podrobnější analýzy dat, automatizace a zrychlení komunikace uživatele 
se systémem.    
STS je určen k provozu na serverové infrastruktuře v rámci paměťové instituce, kde je napojen na další součásti ekosystému. 
Jednou z těchto součástí je archivační systém Archivematica, který je využíván ve smyslu referenčního modelu OAIS pro 
dlouhodobou ochranu digitálního obsahu.  Dále STS spolupracuje s katalogem založeným na systému CollectiveAccess 
a s Emulačním a prezentačním centrem (jiným výstupem projektu). Architektura STS je podrobněji popsána v dokumentaci.

![Koncept](Images/STS.png)

Tento repozitář obsahuje dokumentaci popisující architekturu a řešení Systému pro technickou správu vytvořeného 
pro dlouhodobou  ochranu počítačových her. Systém je zamýšlený pro provoz v rámci infrastruktury paměťových institucí.

## Odkazy na zdrojové kódy a další informace související s STS 

* [Dokumentace STS](https://raw.githubusercontent.com/iimcz/technical-management-system/main/STS_DR-SW-01-2026_dokumentace.pdf) 
* [Uživatelský manuál](https://raw.githubusercontent.com/iimcz/technical-management-system/main/STS_DR-SW-01-2026_udokumentace.pdf) 
* [Protokol o testování STS](https://raw.githubusercontent.com/iimcz/technical-management-system/main/STS_PTF-DR-SW-01-2026.pdf) 
* Zdrojové soubory STS: [Backend - repozitář](https://github.com/iimcz/tms-backend), [Frontend - repozitář](https://github.com/iimcz/tms-ui)
* [Dokumentace zdrojového kódu](https://raw.githubusercontent.com/iimcz/technical-management-system/main/STS_DR-SW-01-2026_zsdokumentace.pdf)
* [Licence](https://github.com/iimcz/technical-management-system/blob/main/LICENCE)


# Dokumentace k ostatním částem ekosystému

* [Emulační a prezentační centrum (EPC) - repozitář](https://github.com/iimcz/emulation-presentation-center)
* [Multisystémová akviziční stanice (MAS) - repozitář](https://github.com/iimcz/mas-firmware)

------
------

# Technical management system
Documentation of the result type R in the NAKI III project - System for Technical Management (DR-SW-01-2026).

The Technical Management System (STS) is a software complex consisting of components implemented in the C\#, Typescript and Python languages.
STS consists of two parts \- the Control Module and the AI ​​Module. Their purpose is to ensure and manage the processes leading to the access of the archived
computer game to users in the role of researchers. The main responsibilities of the STS include preparing the game for launch, processing data for researchers
and managing user roles and rights. The first type means ensuring the identification of the archived game and the corresponding runtime environment
and handing it over to the Emulation and Presentation Center (another part of the entire ecosystem). The second type corresponds to the analysis of paratexts and metadata and their
accessibility. The third type deals with role management and user identification. In the area of ​​data processing, analysis and identification, the STS uses
AI models (OCR model, Embedding model and LLM) for the purpose of more detailed data analysis, automation and acceleration of user communication
with the system.
STS is intended to operate on a server infrastructure within a memory institution, where it is connected to other components of the ecosystem.
One of these components is the Archivematica archiving system, which is used in the sense of the OAIS reference model for
long-term preservation of digital content. STS also cooperates with a catalog based on the CollectiveAccess system
and with the Emulation and Presentation Center (another project output). The architecture of STS is described in more detail in the documentation.

This repository contains documentation describing the architecture and solution of the Technical Management System created
for the long-term preservation of computer games. The system is intended to operate within the infrastructure of memory institutions.

