# 🧠 Resum complet RA1 – Sistemes ERP-CRM i Odoo

## 1. Llicències de programari
Una **llicència** és un acord legal que estableix els drets i obligacions d’ús d’un programari.

### Tipus principals
- **Lliure (Open Source):** Permet accedir, modificar i redistribuir el codi font. Ex: GPL, MIT.
- **Propietària:** No permet modificar el codi; l’empresa conserva els drets. Ex: Windows.
- **Freeware:** Gratuït però sense codi obert. Ex: Skype.
- **Shareware:** Es pot provar temporalment, després cal pagar per la versió completa.

---

## 2. Evolució dels models de desplegament

### Des del mainframe fins al cloud computing
1. **Anys 60-70 – Mainframes:**  
   Aplicacions centralitzades en grans ordinadors. Els usuaris accedien mitjançant terminals sense potència pròpia.
2. **Anys 80 – Client/Servidor:**  
   Les aplicacions s’executen al client i les dades s’emmagatzemen al servidor. Problema: difícil actualitzar moltes màquines.
3. **Anys 90 – 3 capes (Presentació – Negoci – Dades):**  
   Solució més flexible, amb un servidor d’aplicacions entre client i base de dades.
4. **Anys 2000 – Web:**  
   Les aplicacions passen a funcionar des del navegador (no cal instal·lació al client).
5. **Actualitat – Cloud Computing:**  
   Tot s’executa i s’emmagatzema al núvol. Tres models principals: **IaaS, PaaS i SaaS.**

---

## 3. Models de desplegament en el núvol

### IaaS – Infrastructure as a Service
- Ofereix **infraestructura virtual** (servidors, xarxa, emmagatzematge).  
- L’usuari controla el sistema operatiu i aplicacions, però **no el maquinari**.
- **Exemples:** AWS EC2, Google Cloud.
- **Avantatges:** Flexible, escalable, econòmic, control total sobre les aplicacions.

### PaaS – Platform as a Service
- Proporciona una **plataforma** per desenvolupar aplicacions sense preocupar-se de la infraestructura.  
- L’usuari controla les seves aplicacions, però no la infraestructura.
- **Exemples:** Google App Engine, AWS Elastic Beanstalk, Heroku.
- **Avantatges:** Escalable, fàcil de desplegar, ideal per a desenvolupadors.

### SaaS – Software as a Service
- El programari s’allotja i s’executa al núvol.  
- L’usuari només pot **configurar i utilitzar** l’aplicació.
- **Exemples:** Google Workspace, Dropbox, Odoo Online.
- **Avantatges:** No cal instal·lació, accessible des de qualsevol lloc, manteniment i actualitzacions automàtiques.
- **Aplicació a Odoo:** Odoo Online és un exemple de **SaaS educatiu**, ja que s’executa totalment en el núvol.

---

## 4. Diferències entre models
| Model | Control de l’usuari | Exemple | Avantatge principal |
|--------|--------------------|----------|---------------------|
| **IaaS** | Infraestructura | AWS EC2 | Flexibilitat total |
| **PaaS** | Plataforma | Google App Engine | Fàcil desenvolupament |
| **SaaS** | Aplicació | Odoo Online | Ús immediat sense instal·lació |

> ⚠️ No confondre una aplicació **al núvol** (IaaS/PaaS) amb una aplicació **com a servei** (SaaS).

---

## 5. Requeriments associats a un desplegament
Tot ERP o aplicació empresarial necessita:

### Requeriments directes
- **Maquinari:** RAM, CPU, disc dur suficient per als servidors (aplicacions, web i base de dades).
- Possibilitat de **virtualitzar** servidors.

### SGBD (Sistema de Gestió de Bases de Dades)
- Controla i gestiona la base de dades (integritat, accés i recuperació).  
- Exemples: PostgreSQL, MySQL, Oracle, Access.
- Escollir segons la mida de l’empresa i el volum de dades.

### Requeriments indirectes
- Recursos addicionals necessaris per al funcionament de l’SGBD escollit.

### Mecanismes de còpies de seguretat (backup)
- **En calent:** es fan mentre el sistema funciona (necessari per empreses 24×7).
- **En fred:** durant hores de baixa activitat.
- **Registres (logs):** permeten restaurar els moviments entre còpies.

### Recuperació davant errors de maquinari
- Recomanada la **virtualització** i l’ús de **sistemes NAS amb RAID** per assegurar la disponibilitat.
- Permeten arrencar els servidors en altres màquines ràpidament.

---

## 6. Sistemes ERP

### Definició
Un **ERP (Enterprise Resource Planning)** integra tots els processos i dades d’una empresa en un únic sistema.

### Característiques principals
1. **Integral:** agrupa tots els processos en un sol sistema.
2. **Modular:** cada departament (compres, vendes, RRHH...) té un mòdul.
3. **Adaptable:** configurable segons les necessitats de cada empresa.

### Components
- **Fitxers mestres:** dades bàsiques (clients, productes, proveïdors...).
- **Fulls de ruta:** defineixen processos.
- **Llistes de materials:** control d’inventari i producció.

### Avantatges
- Informació centralitzada i sense duplicats.  
- Millor comunicació entre departaments.  
- Menys errors i més eficiència.

---

## 7. Factors d’implantació i causes de fracàs
### Causes freqüents de fracàs
1. Definició incorrecta dels processos.
2. Falta de suport de la direcció.
3. Personal poc format.
4. Resistència al canvi.
5. Planificació deficient.
6. Elecció errònia del programari.
7. Mala comunicació.
8. Recursos insuficients.
9. Gestió del projecte inadequada.
10. Escassa personalització del sistema.

### Factors d’èxit
- Bona **planificació** i **gestió del canvi**.  
- **Formació** adequada del personal.  
- Implicació de la direcció.

---

## 8. Contextualització d’Odoo
Odoo és un **ERP modular i open source**, que pot funcionar en mode **SaaS (Odoo Online)** o **on-premise**.  
La seva gran adaptabilitat i interfície web el fan ideal per a **PIMEs** i per a **ús educatiu**.
