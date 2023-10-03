#include <iostream>
#include <cmath>
#include <bitset>
#include <iomanip>

int main() {
    int Polecenie, a, b;
    double wynik;
    Polecenie = 0;

    do {
        std::cout << "[1] Dodawanie"
                  << std::endl << "[2] Odejmowanie"
                  << std::endl << "[3] Mnozenie"
                  << std::endl << "[4] Dzielenie"
                  << std::endl << "[5] Pierwiastkowanie"
                  << std::endl << "[6] Konwersja na binarny i szesnastkowy"
                  << std::endl << "[7] Rezygnuj"
                  << std::endl << "Twoje polecenie:";

        std::cin >> Polecenie;

        switch (Polecenie) {
        case 1:
            std::cout << "Podaj pierwsza liczbe:";
            std::cin >> a;
            std::cout << "Podaj druga liczbe:";
            std::cin >> b;
            wynik = a + b;
            break;

        case 2:
            std::cout << "Podaj pierwsza liczbe:";
            std::cin >> a;
            std::cout << "Podaj druga liczbe:";
            std::cin >> b;
            wynik = a - b;
            break;

        case 3:
            std::cout << "Podaj pierwsza liczbe:";
            std::cin >> a;
            std::cout << "Podaj druga liczbe:";
            std::cin >> b;
            wynik = a * b;
            break;

        case 4:
            std::cout << "Podaj pierwsza liczbe:";
            std::cin >> a;
            std::cout << "Podaj druga liczbe:";
            std::cin >> b;
            if (b != 0) {
                wynik = static_cast<double>(a) / b;
            } else {
                std::cout << "Dzielenie przez zero jest niedozwolone." << std::endl;
                continue; // Powrót do pętli
            }
            break;

        case 5:
            std::cout << "Podaj liczbę do pierwiastkowania:";
            std::cin >> a;
            if (a >= 0) {
                wynik = std::sqrt(static_cast<double>(a));
            } else {
                std::cout << "Nie można obliczyć pierwiastka z liczby ujemnej." << std::endl;
                continue; // Powrót do pętli
            }
            break;

        case 6:
            std::cout << "Podaj liczbę do konwersji:";
            std::cin >> a;
            std::cout << "Liczba w formacie binarnym: " << std::bitset<32>(a) << std::endl;
            std::cout << "Liczba w formacie szesnastkowym: 0x" << std::hex << std::uppercase << a << std::endl;
            continue; // Nie wyświetlaj wyniku liczbowego

        case 7:
            break;

        default:
            std::cout << "Nieprawidlowe polecenie." << std::endl;
        }

        if (Polecenie != 6 && Polecenie != 7) {
            std::cout << "Wynik: " << wynik << std::endl;
        }

    } while (Polecenie != 7);

    std::cout << "No to dowidzenia!";
    return 0;
}