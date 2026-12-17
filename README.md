## Membrii echipei

- Olah Kristian-Daniel
- Stoica Alexandru Cristian
- Rusu Mihai

## Împărțirea muncii propusă

### Olah Kristian-Daniel - Locuri de parcare, vehicule și abonamente

Funcționalități:

- F2 - Gestionarea locurilor de parcare (nivel, zonă, tip)
- F3 - Vizualizarea locurilor libere, pe categorii de vehicul
- F7 - Blocarea și deblocarea unui loc pentru mentenanță
- F8 - Cumpărarea unui abonament lunar
- Implementarea regulilor R2, R4 (locuri permise) și R6

Clase:

- LocParcare
- ICategorieVehicul
- Autoturism
- Motocicleta
- Utilitar
- AbonamentLunar

Responsabilități tehnice:

- Moștenire și polimorfism
- Interfața cu consola

### Stoica Alexandru Cristian - Sesiuni de parcare și tarifare

Funcționalități:

- F4 - Începerea unei sesiuni de parcare
- F5 - Încheierea sesiunii și afișarea sumei de plată
- F6 - Achitarea sesiunii
- Implementarea regulilor R1, R3 și R4 (tarif pe categorie)

Clase:

- FisaAbonat
- SesiuneParcare
- PoliticaTarifare
- SumaLei
- NumarInmatriculare
- IntervalTimp

Responsabilități tehnice:

- Încapsulare și validarea datelor

### Rusu Mihai - Utilizatori, contestații și rapoarte

Funcționalități:

- F1 - Autentificarea cu utilizator și parolă
- F6 - Contestarea sumei și rezolvarea contestației de către operator
- F9 - Raportul de ocupare
- Implementarea regulii R5

Clase:

- Utilizator
- StatusSesiune
- ServiciuAutentificare
- ServiciuRapoarte

Responsabilități tehnice:

- Ciclul de viață al sesiunii
- Persistența datelor în format JSON
### Diagrama de clase
- ![Diagrama de clase](docs/diagrama-clase-v2.png)
