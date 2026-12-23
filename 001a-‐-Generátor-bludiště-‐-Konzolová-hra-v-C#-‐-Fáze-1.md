# 999a – Generátor bludiště – konzolová aplikace v C# – fáze 1

## 1. Popis problému a zadání

Bludiště představuje soustavu cest a stěn, ve které je úkolem najít cestu z počátečního bodu do cíle. Bludiště se často využívají v logických hrách, ale také při výuce programování, protože umožňují procvičit práci s poli, cykly, podmínkami a různými algoritmy.

Cílem semestrálního projektu je vytvořit **konzolovou aplikaci v jazyce C#**, která bude schopna generovat bludiště a postupně nabídne další funkce, například nastavení jeho velikosti, pohyb hráče nebo automatické nalezení cesty k cíli.

Program bude vyvíjen postupně v několika etapách. V první etapě vytvoříme jednoduché bludiště, které bude předem definované a zobrazí se v konzoli. V dalších etapách budeme aplikaci rozšiřovat o nové funkce a vylepšovat její vzhled i ovládání.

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

První verze bude představovat MVP (*Minimum Viable Product*), tedy nejjednodušší funkční podobu aplikace.

Každá další etapa bude navazovat na předchozí a přinese konkrétní funkční nebo vizuální vylepšení.

### Plán vývoje

| Etapa | Obsah | Stav |
|---|---|---|
| 1 – MVP | Vytvoření dvourozměrného pole, vykreslení bludiště a možnost opakování | Připraven zdrojový kód |
| 2 | Náhodné generování bludiště pomocí algoritmu | Plánováno |
| 3 | Nastavení velikosti bludiště uživatelem | Plánováno |
| 4 | Vizuální vylepšení pomocí barev a znaků | Plánováno |
| 5 | Interaktivní pohyb hráče pomocí klávesnice | Plánováno |
| 6 | Automatické nalezení nejkratší cesty bludištěm | Plánováno |
| 7 | Hlavní menu, nastavení, statistiky a dokončení aplikace | Plánováno |

Po dokončení každé etapy program otestujeme, uložíme jeho aktuální verzi do GitHub repozitáře a doplníme dokumentaci.

### 2.1 Iterativní a inkrementální vývoj s prvky agilního přístupu

Při vývoji projektu budeme využívat tři základní principy.

| Princip | Využití v projektu |
|---|---|
| **Iterativní vývoj** | Budeme se vracet k již vytvořenému programu, opravovat chyby a vylepšovat jeho funkčnost. |
| **Inkrementální vývoj** | V každé etapě přidáme novou funkci, například generování bludiště nebo pohyb hráče. |
| **Agilní přístup** | Podle výsledků testování a získaných zkušeností budeme moci upravovat plán dalších etap. |

Připravený plán vývoje není neměnný. Pokud během programování zjistíme, že některá funkce vyžaduje další úpravy, můžeme změnit pořadí etap nebo přidat mezietapu.

Důležité je, aby každá dokončená verze programu byla funkční a abychom dokázali vysvětlit její řešení.

### 2.2 Průběh jedné vývojové iterace

Každá etapa bude probíhat podle následujícího postupu:

1. Stanovíme si cíl dané etapy.
2. Navrhneme způsob řešení a potřebné datové struktury.
3. Upravíme nebo rozšíříme zdrojový kód.
4. Program spustíme a vyzkoušíme jeho funkčnost.
5. Opravíme případné chyby.
6. Uložíme funkční verzi do GitHub repozitáře.
7. Doplníme dokumentaci a zhodnotíme dosažené výsledky.

Při vývoji můžeme využívat také nástroje umělé inteligence, například pro vysvětlení algoritmů, hledání chyb nebo návrh testovacích scénářů.

Veškerý vytvořený kód však musíme chápat a dokázat vysvětlit.

### 2.3 Příklad agilního přístupu v našem projektu

Předpokládejme, že při vytváření náhodného generátoru zjistíme, že některá vygenerovaná bludiště nejsou průchozí a neexistuje cesta mezi startem a cílem.

V takovém případě bychom mohli upravit plán a před další etapou přidat kontrolu průchodnosti bludiště.

Tato kontrola by zajistila, že každé vytvořené bludiště bude možné vyřešit.

Jedná se pouze o příklad možné úpravy plánu, nikoliv o již provedenou změnu.

### 2.4 Průběžná dokumentace vývoje

Po dokončení každé etapy zaznamenáme:

1. Co bylo cílem dané etapy.
2. Jaké funkce jsme implementovali.
3. Jaké datové struktury a algoritmy jsme použili.
4. Jak jsme program testovali.
5. Jaké chyby se objevily a jak jsme je vyřešili.
6. Co plánujeme v následující etapě.

Dokumentace bude postupně doplňována na GitHub Wiki.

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

Následně se uživatele zeptá, zda chce bludiště zobrazit znovu, nebo program ukončit.

V této etapě zatím nebudeme řešit náhodné generování ani pohyb hráče.

### 3.2 Vstupy a výstupy

V první verzi nebude uživatel zadávat rozměry ani podobu bludiště.

Jediným vstupem bude volba, zda chce program opakovat.

| Vstup | Popis |
|---|---|
| `again` | Textová proměnná určující opakování programu |
| `a` | Opakované zobrazení bludiště |
| `n` | Ukončení programu |

Program bude akceptovat také velká písmena `A` a `N`.

Při zadání jiné hodnoty zobrazí chybovou hlášku a požádá uživatele o nový vstup.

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
11. Při zadání `a` program zopakujeme, při zadání `n` ho ukončíme.

Použití dvou vnořených cyklů umožňuje postupně procházet všechny řádky a sloupce bludiště.

Díky tomu nebude nutné vypisovat jednotlivé znaky ručně.

### 3.5 Zdrojový kód – Program.cs

Program využívá základní konstrukce jazyka C#, především proměnné, dvourozměrné pole, cykly a podmínky.

Kód je určen pro konzolovou aplikaci C# s top-level statements.

```csharp
string again = "a";

while (again == "a")
{
    Console.Clear();

    Console.WriteLine("==============================");
    Console.WriteLine("       GENERÁTOR BLUDIŠTĚ");
    Console.WriteLine("==============================");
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
    Console.Write("Chcete zobrazit bludiště znovu? (a/n): ");
    again = (Console.ReadLine() ?? "n").ToLower();

    // 6. Kontrola uživatelského vstupu
    while (again != "a" && again != "n")
    {
        Console.Write("Neplatná volba! Zadejte a nebo n: ");
        again = (Console.ReadLine() ?? "n").ToLower();
    }
}

Console.WriteLine();
Console.WriteLine("Program byl ukončen.");
```

### 3.6 Uživatelská příručka a ukázka běhu

#### Spuštění programu

1. Otevřeme projekt v prostředí Visual Studio Code.
2. Spustíme konzolovou aplikaci.
3. Program automaticky zobrazí připravené bludiště.
4. Pod bludištěm se zobrazí legenda použitých znaků.
5. Zadáním `a` můžeme bludiště zobrazit znovu.
6. Zadáním `n` program ukončíme.

#### Ukázka výstupu

Předpokládaný výstup programu:

```text
==============================
       GENERÁTOR BLUDIŠTĚ
==============================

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

Chcete zobrazit bludiště znovu? (a/n):
```

#### Ukázka chybného vstupu

Pokud uživatel zadá jinou hodnotu než `a` nebo `n`, program zobrazí chybovou hlášku.

```text
Chcete zobrazit bludiště znovu? (a/n): x
Neplatná volba! Zadejte a nebo n: 5
Neplatná volba! Zadejte a nebo n: a
```

Po zadání správné hodnoty program pokračuje.

Skutečné screenshoty z běhu programu budou doplněny po jeho spuštění a otestování.

### 3.7 Testovací scénáře

Pro ověření správné funkčnosti programu připravíme následující testy.

| Test | Vstup | Očekávaný výsledek |
|---|---|---|
| Spuštění programu | Bez vstupu | Zobrazí se bludiště o velikosti 11 × 11 |
| Opakování | `a` | Bludiště se znovu vykreslí |
| Ukončení | `n` | Program se ukončí |
| Chybný vstup | `x` | Program zobrazí chybovou hlášku |
| Číselný vstup | `123` | Program požádá o nové zadání |
| Velké písmeno | `A` | Program zopakuje zobrazení |
| Velké písmeno | `N` | Program se ukončí |
| Prázdný vstup | Enter | Program požádá o správnou volbu |

Tabulka obsahuje očekávané výsledky. Skutečné výsledky testování doplníme po vyzkoušení programu.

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

### 3.9 Ukončení etapy a verzování

Po dokončení implementace a úspěšném otestování uložíme první verzi programu do GitHub repozitáře.

Každá další etapa bude mít vlastní commit, aby bylo možné sledovat postupný vývoj aplikace.

Příklad zprávy prvního commitu:

```text
Etapa 1: MVP - vykreslení základního bludiště
```

Součástí první verze bude zdrojový kód `Program.cs` a odpovídající dokumentace na GitHub Wiki.

### 3.10 Vyhodnocení etapy a aktualizace plánu

První etapa je zaměřena na vytvoření jednoduchého funkčního základu aplikace.

Připravený program obsahuje dvourozměrné pole s bludištěm, jeho vykreslování v konzoli a možnost opakování.

| Oblast | Záznam |
|---|---|
| Plán etapy | Vytvoření a zobrazení základního bludiště |
| Implementace | Připraven zdrojový kód s dvourozměrným polem a vykreslováním |
| Výsledky testování | Doplníme po spuštění programu |
| Zjištěné problémy | Doplníme podle výsledků testování |
| Zpětná vazba | Zatím nebyla zaznamenána |
| Změna původního plánu | Zatím žádná |
| Následující krok | Implementace náhodného generování bludiště |

Po ověření správné funkčnosti první verze budeme pokračovat další etapou.

---

## 4. Další etapy

V následující etapě rozšíříme program o **náhodné generování bludiště**.

Místo pevně definovaného dvourozměrného pole bude program vytvářet nové bludiště pomocí generovacího algoritmu.

Pro generování plánujeme využít algoritmus *Recursive Backtracking*, který postupně vytváří průchozí cesty mezi jednotlivými políčky.

Cílem bude zajistit, aby každé vygenerované bludiště obsahovalo průchozí cestu mezi startem a cílem.

Další etapy se zaměří na nastavení velikosti, vizuální vylepšení, interaktivní ovládání a automatické řešení bludiště.

Podrobný rozbor, zdrojový kód a testovací scénáře budeme doplňovat postupně během vývoje.