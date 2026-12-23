# Generátor bludiště – konzolová aplikace v C# – fáze 1

## 1. Popis problému a zadání

Bludiště představuje soustavu cest a stěn, ve které je úkolem najít cestu z počátečního bodu do cíle. 

Cílem semestrálního projektu je vytvořit **konzolovou aplikaci v jazyce C#**, která bude schopna generovat bludiště a postupně nabídne další funkce, například nastavení jeho velikosti, pohyb hráče nebo automatické nalezení cesty k cíli.

### Požadavky na výslednou aplikaci

1. Program bude umožňovat vytváření a zobrazování bludiště v konzoli.
2. Bludiště bude tvořeno dvourozměrným polem, které bude obsahovat stěny, cesty, start a cíl.
3. Pokročilejší verze bude umožňovat náhodné generování bludiště.
4. Uživatel si bude moci nastavit velikost generovaného bludiště.
5. Program bude využívat barvy a různé znaky pro přehlednější zobrazení.
6. Uživatel bude moci procházet bludištěm pomocí klávesnice.
7. Program bude umožňovat automatické nalezení cesty ze startu do cíle.
8. Výsledná aplikace bude obsahovat hlavní menu pro výběr jednotlivých funkcí.
9. Program bude kontrolovat uživatelské vstupy a umožní opakované spuštění bez nutnosti ukončení aplikace.

### Omezení programu

Aplikace bude vytvořena pouze pro konzolové prostředí. Nebude obsahovat klasické grafické uživatelské rozhraní.

V první etapě bude bludiště pevně definované a bude mít velikost 11 × 11 políček. Nebude zatím možné měnit jeho rozměry ani se v něm pohybovat.

Náhodné generování, interaktivní ovládání a další funkce budou přidávány postupně v následujících etapách.

---

## 2. Rozbor řešení a plán vývoje

Projekt budeme vytvářet **iterativním a inkrementálním způsobem**. Nejprve vytvoříme jednoduchou funkční verzi programu, kterou budeme postupně rozšiřovat.

### Plán vývoje

| Etapa | Obsah | Stav |
|---|---|---|
| 1 – MVP | Vytvoření dvourozměrného pole, vykreslení bludiště a možnost opakování | Rozpracováno |
| 2 | Náhodné generování bludiště pomocí algoritmu | Plánováno |
| 3 | Nastavení velikosti bludiště uživatelem | Plánováno |
| 4 | Vizuální vylepšení pomocí barev a znaků | Plánováno |
| 5 | Interaktivní pohyb hráče pomocí klávesnice | Plánováno |
| 6 | Automatické nalezení nejkratší cesty bludištěm | Plánováno |
| 7 | Hlavní menu, nastavení, statistiky a dokončení aplikace | Plánováno |

### 2.1 Iterativní a inkrementální vývoj s prvky agilního přístupu

Při vývoji projektu budeme využívat tři základní principy.

| Princip | Využití v projektu |
|---|---|
| **Iterativní vývoj** | Budeme se vracet k již vytvořenému programu, opravovat chyby a vylepšovat jeho funkčnost. |
| **Inkrementální vývoj** | V každé etapě přidáme novou funkci, například generování bludiště nebo pohyb hráče. |
| **Agilní přístup** | Podle výsledků testování a získaných zkušeností budeme moci upravovat plán dalších etap. |

---

## 3. Etapa 1 – základní funkční verze (MVP)

### 3.1 Co budeme řešit

V první etapě vytvoříme jednoduchou konzolovou aplikaci, která zobrazí předem připravené bludiště.

Bludiště bude mít velikost **11 × 11 políček** a bude uloženo ve dvourozměrném poli.

Jednotlivá políčka budou představována následujícími znaky:

- `#` – stěna, kterou nelze projít.
- ` ` – volná cesta.
- `S` – počáteční pozice.
- `C` – cílová pozice.

Program po spuštění vykreslí bludiště do konzole a zobrazí legendu jednotlivých znaků.

Následně se uživatele zeptá, zda chce bludiště zobrazit znovu.

V této etapě zatím nebudeme řešit náhodné generování ani pohyb hráče.

### 3.2 Vstupy a výstupy

V první verzi nebude uživatel zadávat rozměry ani podobu bludiště.

Jediným vstupem bude volba, zda chce program opakovat.

| Vstup | Popis |
|---|---|
| `again` | Textová proměnná určující opakování programu |
| `a` | Opakované zobrazení bludiště |

Program bude akceptovat také velká písmena `A`.

Při zadání jiné hodnoty se program ukončí.

**Výstupem programu** bude textové bludiště, legenda použitých znaků a dotaz na opakování.

### 3.3 Datové struktury

Pro uložení bludiště použijeme dvourozměrné pole znaků.

```csharp
char[,] maze;
```

Datový typ `char` umožňuje ukládat jednotlivé znaky.

Dvourozměrné pole je vhodné, protože bludiště tvoří řádky a sloupce.

Každé políčko je určeno dvěma indexy:

```csharp
maze[i, j]
```

Kde:

- `i` představuje index řádku.
- `j` představuje index sloupce.

Indexování začíná od nuly.

Například:

```csharp
maze[1, 1]
```

Představuje políčko ve druhém řádku a druhém sloupci. V našem bludišti se zde nachází start označený znakem `S`.

Pro zjištění rozměrů použijeme:

```csharp
int rows = maze.GetLength(0);
int columns = maze.GetLength(1);
```

Metoda `GetLength(0)` vrací počet řádků a `GetLength(1)` počet sloupců.

Dále použijeme proměnnou:

```csharp
string again = "a";
```

Ta bude určovat, zda se má hlavní část programu opakovat.

### 3.4 Algoritmus

Algoritmus první etapy je poměrně jednoduchý.

1. Vytvoříme proměnnou `again` a nastavíme ji na hodnotu `a`.
2. Spustíme cyklus `while`, který umožňuje opakování programu.
3. Vymažeme konzoli a zobrazíme nadpis aplikace.
4. Vytvoříme dvourozměrné pole s předem definovaným bludištěm.
5. Zjistíme počet řádků a sloupců.
6. Pomocí dvou vnořených cyklů `for` projdeme všechny prvky pole.
7. Jednotlivé znaky vypíšeme do konzole.
8. Pod bludištěm zobrazíme legendu.
9. Zeptáme se uživatele, zda chce bludiště zobrazit znovu.
10. Zkontrolujeme zadanou hodnotu.
11. Při zadání `a` program zopakujeme, při zadání jiné hodnoty ho ukončíme.

Použití dvou vnořených cyklů umožňuje postupně procházet všechny řádky a sloupce bludiště.

Díky tomu nebude nutné vypisovat jednotlivé znaky ručně.

### 3.5 Zdrojový kód – Program.cs

Program využívá základní konstrukce jazyka C#, především proměnné, dvourozměrné pole, cykly a podmínky.

Kód je určen pro konzolovou aplikaci C#.
```csharp
string again = "a";

while (again == "a")
{
    Console.Clear();

    Console.WriteLine("*********************************");
    Console.WriteLine("*******GENERÁTOR BLUDIŠTĚ********");
    Console.WriteLine("*********************************");
    Console.WriteLine("**********Petr Pivoňka***********");
    Console.WriteLine("*********************************");
    Console.WriteLine();

    // 1. Vytvoření dvourozměrného pole bludiště
    char[,] maze =
    {
        {'#','#','#','#','#','#','#','#','#','#','#'},
        {'#','S',' ',' ','#',' ',' ',' ',' ',' ','#'},
        {'#',' ','#',' ','#',' ','#','#','#',' ','#'},
        {'#',' ','#',' ',' ',' ','#',' ',' ',' ','#'},
        {'#',' ','#','#','#',' ','#',' ','#','#','#'},
        {'#',' ',' ',' ','#',' ',' ',' ','#',' ','#'},
        {'#','#','#',' ','#','#','#',' ','#',' ','#'},
        {'#',' ',' ',' ',' ',' ','#',' ',' ',' ','#'},
        {'#',' ','#','#','#',' ','#','#','#',' ','#'},
        {'#',' ',' ',' ',' ',' ',' ',' ',' ','C','#'},
        {'#','#','#','#','#','#','#','#','#','#','#'}
    };

    // 2. Zjištění rozměrů bludiště
    int rows = maze.GetLength(0);
    int columns = maze.GetLength(1);

    // 3. Vykreslení bludiště
    for (int i = 0; i < rows; i++)
    {
        for (int j = 0; j < columns; j++)
        {
            Console.Write(maze[i, j] + " ");
        }

        Console.WriteLine();
    }

    // 4. Zobrazení legendy
    Console.WriteLine();
    Console.WriteLine("Legenda:");
    Console.WriteLine("# = Stěna");
    Console.WriteLine("S = Start");
    Console.WriteLine("C = Cíl");
    Console.WriteLine();

    // 5. Možnost opakování programu
    // Možnost opakování programu
    Console.WriteLine();
    Console.Write("Pro opakovaní programu stiskněte klavesu A. Poté potvrďte klavesou Enter: ");
    again = Console.ReadLine() ?? "";
}

```

### 3.6 Uživatelská příručka a ukázka běhu

#### Spuštění programu

1. Spustíme konzolovou aplikaci.
2. Program automaticky zobrazí připravené bludiště.
3. Pod bludištěm se zobrazí legenda použitých znaků.
4. Zadáním `a` můžeme bludiště zobrazit znovu.
5. Zadáním jiné hodnoty se program ukončí.
#### Ukázka výstupu

Předpokládaný výstup programu:

```text
*********************************                                                                                                                                                                                                                                                                                      
*******GENERÁTOR BLUDIŠTĚ********                                                                                                                                                                                                                                                                                      
*********************************                                                                                                                                                                                                                                                                                      
**********Petr Pivoňka***********                                                                                                                                                                                                                                                                                      
*********************************

# # # # # # # # # # #
# S     #           #
#   #   #   # # #   #
#   #       #       #
#   # # #   #   # # #
#       #       #   #
# # #   # # #   #   #
#           #       #
#   # # #   # # #   #
#                 C #
# # # # # # # # # # #

Legenda:
# = Stěna
S = Start
C = Cíl

Pro opakovaní programu stiskněte klavesu A. Poté potvrďte klavesou Enter:
```
Screenshot po spuštění programu

<img width="531" height="459" alt="image" src="https://github.com/user-attachments/assets/af0a4a6c-c9dd-44cd-9277-20881a006c32" />


### 3.7 Testovací scénáře

Pro ověření správné funkčnosti programu připravíme následující testy.

| Test | Vstup | Očekávaný výsledek |
|---|---|---|
| Spuštění programu | Bez vstupu | Zobrazí se bludiště o velikosti 11 × 11 |
| Opakování | `a` | Bludiště se znovu vykreslí |
| Velké písmeno | `A` | Program zopakuje zobrazení |
| Prázdný vstup | Enter | Program se ukončí |
| Ukončení | Jiná hodnota než je a | Program se ukončí |

### 3.8 Co bychom měli umět vysvětlit

Po dokončení první etapy bychom měli dokázat odpovědět na následující otázky:

1. Proč jsme pro uložení bludiště použili dvourozměrné pole?
2. Jaký je rozdíl mezi datovými typy `char` a `string`?
3. Jak funguje indexování dvourozměrného pole?
4. K čemu slouží metoda `GetLength()`?
5. Proč při vykreslování používáme dva vnořené cykly `for`?
6. Jaký je rozdíl mezi `Console.Write()` a `Console.WriteLine()`?
7. Jak funguje cyklus `while`?
8. Jak program kontroluje uživatelský vstup?
9. Proč zatím používáme pevně definované bludiště?
10. Jak bychom mohli program rozšířit o náhodné generování?

### 3.9 Vyhodnocení etapy a aktualizace plánu

První etapa je zaměřena na vytvoření jednoduchého funkčního základu aplikace.

Připravený program obsahuje dvourozměrné pole s bludištěm, jeho vykreslování v konzoli a možnost opakování.

| Oblast | Záznam |
|---|---|
| Plán etapy | Vytvoření a zobrazení základního bludiště |
| Implementace | Připraven zdrojový kód s dvourozměrným polem a vykreslováním |
| Výsledky testování | Základní program nemá žádné user chyby |
| Zjištěné problémy | Problémy zatím nenastaly |
| Změna původního plánu | Zatím žádná |
| Následující krok | Implementace náhodného generování bludiště |


---

## 4. Další etapy

V následující etapě rozšíříme program o **náhodné generování bludiště**.

Místo pevně definovaného dvourozměrného pole bude program vytvářet nové bludiště pomocí generovacího algoritmu.

Pro generování plánujeme využít algoritmus *Recursive Backtracking*, který postupně vytváří průchozí cesty mezi jednotlivými políčky.

Cílem bude zajistit, aby každé vygenerované bludiště obsahovalo průchozí cestu mezi startem a cílem.

Další etapy se zaměří na nastavení velikosti, vizuální vylepšení, interaktivní ovládání a automatické řešení bludiště.

Podrobný rozbor, zdrojový kód a testovací scénáře budeme doplňovat postupně během vývoje.