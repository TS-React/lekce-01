# Lekce 1: Úvod do TypeScriptu

TypeScript je oblíbený jazyk mezi vývojáři po celém světě. Většina moderních front-endových projektů vzniká právě v TypeScriptu.

## Co je to Typescript a proč ho používat?

TypeScript je rozšíření jazyka JavaScript, které do něj přidává statické typování. V praxi to znamená, že už při psaní kódu můžeš určit, jaký typ hodnoty bude mít proměnná, funkce nebo objekt. Překladač tě upozorní na chyby dřív, než kód vůbec spustíš. Omezí se tím počet potenciálních chyb a zvýší se bezpečnost kódu. TypeScript také ve spolupráci s dalšími nástroji zvyšuje vývojářské pohodlí díky nápědám v editoru, automatickému doplňování, lepším možnostem při refaktoringu.

### Klíčové vlastnosti

- **Statické typy** – Typy se kontrolují při překladu, takže odhalíš chyby ještě před spuštěním programu.
- **Kompatibilita s JavaScriptem** – Každý platný JavaScript je zároveň platný TypeScript.
- **Překlad do JS** – TypeScript se kompiluje (překládá) do čistého JavaScriptu, který pak běží v prohlížeči nebo na serveru.
- **Lepší podpora pro vývojáře** – Díky typům máš nápovědu v editoru, automatické doplňování a bezpečnější refaktoring. Kód je lépe dokumentovaný a čitelnější.

## Datové typy v TypeScriptu

TypeScript je **staticky typovaný jazyk**. To znamená, že při vytváření proměnné musíme říct, jaké hodnoty budeme do proměnné ukládat. Jakmile jednou řekneme, že v proměnné bude např. číslo, později v programu už nemůžeme do proměnné uložit např. textový řetězec. Nastavený datový typ je neměnný.

### Základní datové typy

```ts
let count: number = 42;
let message: string = "Hello, TypeScript!";
let isLogged: boolean = true;
```

Trochu zvláštní nám může připadat, že máme speciální datový typ pro hodnoty `null` a `undefined`, které obvykle reprezentují neexistující nebo neznámé hodnoty:

```ts
let data: null = null;
let value: undefined = undefined;
```

Později zjistíme, proč a kdy jsou tyto datové typy užitečné.

### Objekty

Potřebujeme-li do proměnné uložit objekt, mohli bychom typ nastavit na `object`, ale to obvykle v praxi moc nepoužíváme.

My totiž chceme, aby na nás byl TypeScript **přísný**. Typy chceme nastavovat co nestriktnější (*narrow type*). Když nadefinujeme typ jako `objekt`, můžeme do proměnné uložit *jakýkoliv* objekt. Ať už do proměnné uložíme objekt s popisem zaměstnance, objekt s údaji z faktury, nebo výherní tiket z loterie, TypeScript bude spokojený. Objekt jako objekt.

```ts
// toto jde, ale většinou to neděláme
let user: object = { ... };
```

U objektů obvykle chceme nastavit přesný **tvar** (shape), který objekt musí dodržet. To znamená, že nastavíme, jaké přesně vlastnosti v objektu musí být a jakého jsou typu.

V TypeScriptu existují dva způsoby, jako to udělat. Buď pomocí `type` nebo pomocí `interface`. Oba se zapisují velmi podobně, jen s malými rozdíly, a pro naše aktuální  použití mezi nimi neexistuje rozdíl. Odlišnosti v použití si ukážeme v pozdější lekci o pokročilém TypeScriptu.

V obou připadech nejprve nadefinujeme typ/interface a poté vytvoříme proměnnou s tímto typem.

```ts
// pomocí type
type User = {
  name: string;
  age: number;
  isAdmin: boolean;
}

const newUser: User = { ... }
```

```ts
// pomocí interface
interface User {
  name: string;
  age: number;
  isAdmin: boolean;
}

const newUser: User = { ... }
```

Vidíš rozdíl v zápisu `type` a `interface`? My budeme v kurzu preferovat zápis pomocí `type`, ale většinou je úplně jedno, který ze zápisů použiješ. V praxi se můžeš setkat s tím, že zaměstnavatel nebo tým bude mít nastavené vlastní preference/guidelines a ty se budeš muset týmu přizpůsobit.

Občas se může stát, že potřebujeme nadefinovat objekt, ve kterém jsou některé vlastnosti volitelné. Někdy v objektu budou, ale někdy v něm budou chybět. Zá název vlastnosti, která je nepovinná napíšeme otazník `?`.

```ts
// vlastnost isAdmin není povinná
type User = {
  name: string;
  age: number;
  isAdmin?: boolean;
}

// administrátor Honza je platný objekt typu User
const user1: User = {
  name: 'Jan Novák',
  age: 27,
  isAdmin: true,
}

// stejně jako Karel, bez administrátorských práv
const user2: User = {
  name: 'Karel Vomáčka',
  age: 31,
}
```

### Pole

Pro pole také existují dva způsoby, jak nastavit typ. No není ten TypeScript zábava? Je úplně jedno, který zápis použiješ. Osobně si myslím, že první zápis s hranatými závorkami za názvem typu je trochu kratší a přehlednější a budeme ho v kurzu preferovat.

```ts
let numbers: number[] = [1, 2, 3, 4];
let name: Array<string> = ['Alena', 'Jana', 'Linda'];
```

Samozřejmě můžeš chtít mít v programu i pole objektů. V tom případě použijeme typ/interface objektu úplně stejným způsobem, jako základní typy. Když budeme potřeboval pole uživatelů (viz. typ User uvedený výše), napíšeme prostě:

```ts
let users: User[] = [{ ... }, { ... }];
// nebo
let users: Array<User> = [{ ... }, { ... }];
```

## Speciální typy `any` a `void`

`any` je typ, který umožňuje proměnným nabývat hodnot jakéhokoliv typu. V podstatě se pak proměnná bude chovat jako v klasickém JavaScriptu a můžeme do ní uložit libovolnou hodnotu. `any` používej jen velmi výjimečně, protože se tím vzdáváš typové kontroly.

```js
// toto všechno kvůli any projde,
// což je vlastně hrozně špatně
let dynamicValue: any = "This can be anything.";
dynamicValue = 42;
dynamicValue = true;
dynamicValue = { name: 'Emil', age: 27 };
dynamicValue = [1, 2, 3];
```

Typ **void** reprezentuje absenci hodnoty. Používá se obvykle pro funkce, které nic nevracejí. O funkcích si povíme za chvilku v další sekci.

```js
function sayHello(): void {
  console.log("Hello.");
}

const logMessage = (): void => {
  console.log("This is a log message.");
};
```

## Skupina hodnot

Někdy potřebujeme určit, že proměnná může obsahovat pouze konrétní hodnotu. Můžeme hodnotu použít jako typ:

```ts
let name: 'Alena' = 'Alena';

// chyba, jméno může být pouze Alena
name = 'Lucie'
```

To obvykle není příliš užitečné, ale můžeme si vytvořit typ, který obsahuje **skupinu hodnot** (tzv. union values):

```ts
type Direction = 'sever' | 'jih' | 'východ' | 'západ';

let direction: Direction = 'jih';

// chyba, může obsahovat pouze sever, jih, východ nebo západ
direction = 'rovně';
```

## Export a import typů

JavaScriptové/TypeScriptové aplikace jsou často složené z více souborů, např. v Reactu může každý soubor obsahovat jednu komponentu. Komponenty ze souboru exportujeme, abychom je pak mohli naimportovat v místě, kde je chceme použít.

To stejné platí i pro typy. Typy obvykle definujeme v souboru, kde to pro ně dává největší smysl a obvykle je ze souboru exportujeme, protože je pravděpodobné, že nastavený typ budeme potřebovat i jinde v aplikaci.

```ts
// v souboru person.ts
export type Person = {
  name: string;
  age: number;
  hasDog: boolean;
}
```

V jiném souboru, kde typ potřebujeme, ho můžeme jednoduše naimportovat.

```ts
import type { Person } from './person.ts'
```

Všimni si, že nepíšeme jenom `import`, ale `import type`.


---

Pokračuj na → [Cvičení na základní typy](cviceni-zakladni-typy.md)