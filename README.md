// ==========================================
// CZĘŚĆ 1: PODSTAWY, PĘTLE, TABLICE
// ==========================================

/* Zadanie 1
Polecenie: Uruchom przykładowy program w Javascript. Zapoznaj się z operatorami. 
Opisz różnicę między operatorem == a operatorem === .

Odpowiedź:
Operator == (porównanie luźne) porównuje wartości, ale jeśli są różnych typów, 
dokonuje tzw. koercji (konwersji do wspólnego typu). Np. 10 == "10" (zwróci true).
Operator === (porównanie ścisłe) sprawdza wartość ORAZ typ zmiennej, bez konwersji. 
Np. 10 === "10" (zwróci false). Zaleca się używanie ===.
*/

/* Zadanie 2
Polecenie: Zapoznaj się z typami zmiennych w Javascript.
a) Opisz różnicę między let / const / var.
b) Z jakiego rodzaju typowania korzysta Javascript?

Odpowiedź:
a) 
- var: ma zasięg funkcyjny lub globalny, podlega hoistingowi, można go zadeklarować ponownie.
- let: ma zasięg blokowy, nie można go zadeklarować ponownie w tym samym bloku, ale można zmieniać jego wartość.
- const: ma zasięg blokowy, wymaga inicjalizacji przy deklaracji, nie można zmienić przypisania po jego stworzeniu.
b) 
JavaScript korzysta z typowania dynamicznego (typ zmiennej określany jest w czasie działania programu, a nie kompilacji) 
oraz słabego (automatycznie konwertuje typy, np. przy dodawaniu stringa do inta).
*/

/* Zadanie 3
Polecenie: Napisz funkcję printNumbers(nr), która wymagać będzie liczby. Funkcja powinna 
zwrócić tekst, który będzie składał się z kolejnych liczb.
*/
function printNumbers(nr) {
    let result = "";
    for (let i = 1; i <= nr; i++) {
        result += i;
    }
    return result;
}

/* Zadanie 4
Polecenie: Stwórz funkcję generateRandom(min, max), która będzie przyjmować dwie wartości - min i max. 
Funkcja powinna zwrócić losową liczbę z podanego przedziału... Wykorzystaj ją do utworzenia 10 liczb 
z przedziału 1 - 20. Jeżeli połowa z nich będzie większa od 10, wypisz tekst "udało się", 
w przeciwnym razie wypisz w konsoli tekst "niestety nie".
*/
function generateRandom(min, max) {
    return Math.floor(Math.random() * (max - min + 1) + min);
}
{   
    let count = 0;
    for (let i = 0; i < 10; i++) {
        if (generateRandom(1, 20) > 10) count++;
    }
    if (count > 5) console.log("udało się");
    else console.log("niestety nie");
}

/* Zadanie 5
Polecenie: Napisz funkcję checkPalindrom(txt), która zwróci true/false w zależności od tego, 
czy przekazane słowo jest palindromem.
*/
function checkPalindrom(txt) {
    let cleanStr = txt.replace(/[^A-Za-z0-9]/g, '').toLowerCase();
    let reversedStr = cleanStr.split('').reverse().join('');
    return cleanStr === reversedStr;
}

/* Zadanie 6
Polecenie: Stwórz funkcję random(max), która będzie zwracać losową liczbę z zakresu 0 - max. 
Wykorzystaj tą funkcję do wygenerowania 20-elementowej tablicy. Posortuj tą tablicę, 
a następnie wypisz sumę oraz średnią wszystkich liczb z tej tablicy.
*/
function random(max) {
    return Math.floor(Math.random() * (max + 1));
}
{
    let arr = [];
    for (let i = 0; i < 20; i++) arr.push(random(100)); // Przykładowy max=100
    arr.sort((a, b) => a - b);
    let sum = arr.reduce((a, b) => a + b, 0);
    let avg = sum / arr.length;
    // Odkomentuj, żeby sprawdzić działanie:
    // console.log("Posortowana:", arr, "Suma:", sum, "Średnia:", avg);
}

/* Zadanie 7
Polecenie: Biorąc pod uwagę tablicę liczb całkowitych nums posortowaną w porządku niemalejącym, 
usuń duplikaty w miejscu, tak aby każdy unikalny element pojawił się tylko raz... Zwraca k.
*/
function removeDuplicates(nums) {
    if (nums.length === 0) return 0;
    let k = 1;
    for (let i = 1; i < nums.length; i++) {
        if (nums[i] !== nums[i - 1]) {
            nums[k] = nums[i];
            k++;
        }
    }
    return k;
}

/* Zadanie 8
Polecenie: Napisz funkcję znajdującą najdłuższy wspólny ciąg prefiksów w tablicy ciągów. 
Jeśli nie ma wspólnego prefiksu, zwróć pusty ciąg.
*/
function longestCommonPrefix(strs) {
    if (strs.length === 0) return "";
    let prefix = strs[0];
    for (let i = 1; i < strs.length; i++) {
        while (strs[i].indexOf(prefix) !== 0) {
            prefix = prefix.substring(0, prefix.length - 1);
            if (prefix === "") return "";
        }
    }
    return prefix;
}


// ==========================================
// CZĘŚĆ 2: ALGORYTMY (RZYMSKIE, LABIRYNT ITD.)
// ==========================================

/* Zadanie 9
Polecenie: Cyfry rzymskie są reprezentowane przez siedem różnych symboli: I, V, X, L, C, D i M. 
Podając liczbę rzymską, przekonwertuj ją na liczbę całkowitą.
*/
function romanToInt(s) {
    const map = { 'I': 1, 'V': 5, 'X': 10, 'L': 50, 'C': 100, 'D': 500, 'M': 1000 };
    let total = 0;
    for (let i = 0; i < s.length; i++) {
        let curr = map[s[i]];
        let next = map[s[i + 1]];
        if (next && curr < next) total -= curr;
        else total += curr;
    }
    return total;
}

/* Zadanie 10
Polecenie: Jako poszukiwacz przygód, doszedłeś do tajemniczej komnaty... (tablica arr i ciąg str).
Dekodowanie rozpoczynasz w lewym górnym rogu, a następnie powinieneś się poruszać zgodnie z literami... 
Wynikiem powinien być wypisane w konsoli hasło.
*/
{
    const arr = [
        [ 66,  97, 114, 100,   4,   2, 110,  11,   1,   6,  20 ],
        [ 99,   3,  10, 122,  76, 101, 111,   3,  32, 100,   0 ],
        [  6,  22,   1, 111,  32,  10, 110,   7,  97,  97,  67 ],
        [ 60,  97, 116,  32, 100,  23,  97, 114, 100,  32,  34 ],
        [  2, 106,  15,   6, 111,  56,  80,  20,  10,  86,  10 ],
        [ 20, 110, 121,  32, 107,  55,  50,  99, 110, 105,   8 ],
        [ 12,   9,  22, 102,  66, 100,  12, 105,  50,  76, 110 ],
        [ 42,  81, 123,  92,  26,  98,  20,   1,  20,  11,  10 ]
    ];
    const str = "rrrdddllddrrruuurrrddrruurddddlld";
    
    let x = 0, y = 0;
    let password = String.fromCharCode(arr[y][x]);
    
    for (let i = 0; i < str.length; i++) {
        if (str[i] === 'r') x++;
        else if (str[i] === 'l') x--;
        else if (str[i] === 'd') y++;
        else if (str[i] === 'u') y--;
        password += String.fromCharCode(arr[y][x]);
    }
    // console.log(password); // Wypisanie hasła
}

/* Zadanie 11
Polecenie: Biorąc pod uwagę ciąg znaków s składającego się ze słów i spacji, napisz funkcję 
która zwraca długość ostatniego słowa w ciągu.
*/
function lengthOfLastWord(s) {
    let words = s.trim().split(/\s+/);
    return words[words.length - 1].length;
}

/* Zadanie 12
Polecenie: Wspinasz się po schodach. Dotarcie na szczyt zajmuje n kroków. 
Za każdym razem można pokonać 1 lub 2 stopnie. Na ile różnych sposobów można wspiąć się na szczyt?
*/
function climbStairs(n) {
    if (n <= 2) return n;
    let a = 1, b = 2;
    for (let i = 3; i <= n; i++) {
        let temp = a + b;
        a = b;
        b = temp;
    }
    return b;
}


// ==========================================
// CZĘŚĆ 3: OBIEKTY, KLASY, PROTOTYPY
// ==========================================

/* Zadanie 1
Polecenie: Stwórz obiekt currentUser. Obiekt niech ma właściwości: name, surname, email, www, userType, isActive 
oraz metodę show(), która wypisze wszystkie te właściwości w konsoli. Dodatkowo stwórz metodę setActive(active)...
*/
const currentUser = {
    name: "Jan",
    surname: "Kowalski",
    email: "jan@test.pl",
    www: "jankowalski.pl",
    userType: "admin",
    isActive: false,
    show() {
        console.log(`User: ${this.name} ${this.surname}, Email: ${this.email}, WWW: ${this.www}, Type: ${this.userType}, Active: ${this.isActive}`);
    },
    setActive(active) {
        this.isActive = active;
    }
};

/* Zadanie 2
Polecenie: Stwórz klasę book, która będzie miała właściwości: users (tablica) 
oraz metody: addUser, showUsers, findByName, findByPhone, getCount.
*/
class Book {
    constructor() {
        this.users = [];
    }
    addUser(name, age, phone) {
        this.users.push({ name, age, phone });
    }
    showUsers() {
        console.log("Wszyscy użytkownicy w książce:");
        this.users.forEach(u => console.log(`Imię: ${u.name}, Wiek: ${u.age}, Tel: ${u.phone}`));
    }
    findByName(name) {
        const user = this.users.find(u => u.name === name);
        console.log(user ? user : false);
    }
    findByPhone(phone) {
        const user = this.users.find(u => u.phone === phone);
        console.log(user ? user : false);
    }
    getCount() {
        console.log(`Liczba użytkowników w tabeli: ${this.users.length}`);
    }
}

/* Zadanie 3
Polecenie: Stwórz obiekt o nazwie text. Obiekt ten powinien mieć metody: 
check, getCount, getWordsCount, setCapitalize, setMix, generateRandom.
*/
const text = {
    check(txt, word) {
        return txt.includes(word);
    },
    getCount(txt) {
        return txt.length;
    },
    getWordsCount(txt) {
        return txt.trim().split(/\s+/).length;
    },
    setCapitalize(txt) {
        return txt.split(' ').map(w => w.charAt(0).toUpperCase() + w.slice(1)).join(' ');
    },
    setMix(txt) {
        let result = '';
        for (let i = 0; i < txt.length; i++) {
            result += (i % 2 === 0) ? txt[i].toLowerCase() : txt[i].toUpperCase();
        }
        return result;
    },
    generateRandom(lng) {
        const chars = 'abcdefghijklmnopqrstuvwxyz';
        let result = '';
        for (let i = 0; i < lng; i++) {
            result += chars.charAt(Math.floor(Math.random() * chars.length));
        }
        return result;
    }
};

/* Zadanie 4
Polecenie: 
a) Jak się to ma do działania obiektów i "klas" w Javascript? Dlaczego mówimy, że w Javascript klasy są tzw. "syntax sugar"? Opisz mechanizm własnymi słowami.
b) Rozbuduj obiekty typu String dodając im metodę mirror(), która po odpaleniu dla tekstu zwróci jego odbicie.

Odpowiedź a): 
Dziedziczenie w JS opiera się na łańcuchu prototypów (każdy obiekt ma ukryte dowiązanie 
do swojego prototypu, z którego dziedziczy metody i właściwości). Słowo kluczowe "class" 
(wprowadzone w ES6) to tzw. "syntax sugar" (lukier składniowy) – pod spodem to nadal stare 
dziedziczenie prototypowe, ale nowy zapis ułatwia pisanie kodu i upodabnia go do klasycznych 
języków obiektowych takich jak Java czy C++.
*/

// Rozwiązanie b)
String.prototype.mirror = function() {
    return this.split('').reverse().join('');
};

/* Zadanie 5
Polecenie: 
a) Opisz mechanizm (domknięć) własnymi słowami.
b) Stwórz funkcję createCounter, która zwraca funkcję inkrementującą licznik. 

Odpowiedź a): 
Domknięcie (closure) to mechanizm w JavaScript polegający na tym, że funkcja wewnętrzna 
"pamięta" i ma dostęp do zmiennych funkcji zewnętrznej (w której została stworzona), nawet 
po tym, jak ta zewnętrzna funkcja zakończyła swoje działanie. W ten sposób tworzy się 
np. "prywatne" zmienne, do których nie ma dostępu z zewnątrz.
*/

// Rozwiązanie b)
function createCounter() {
    let count = 0; // zamknięta (prywatna) zmienna
    return function() {
        count++;
        return count;
    };
}
