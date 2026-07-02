#include <iostream>
#include <string>

using namespace std;

int main() {
    const int MAX = 5;
    string nome[MAX];
    int idade[MAX];
    int gols[MAX];

    int totalGols = 0;
    int maiorGols = -1;
    string artilheira;

    cout << "=== Cadastro de Jogadoras de Futsal Feminino ===\n\n";

    for (int i = 0; i < MAX; i++) {
        cout << "Jogadora " << i + 1 << endl;

        cout << "Nome: ";
        cin >> nome[i];

        cout << "Idade: ";
        cin >> idade[i];

        cout << "Gols marcados: ";
        cin >> gols[i];

        totalGols += gols[i];

        if (gols[i] > maiorGols) {
            maiorGols = gols[i];
            artilheira = nome[i];
        }

        cout << endl;
    }

    cout << "===== RELATORIO DA EQUIPE =====\n";
    cout << "Total de gols: " << totalGols << endl;
    cout << "Media de gols: " << (float)totalGols / MAX << endl;
    cout << "Artilheira: " << artilheira << " (" << maiorGols << " gols)" << endl;

    cout << "\nLista das jogadoras:\n";
    for (int i = 0; i < MAX; i++) {
        cout << i + 1 << ". " << nome[i]
             << " | Idade: " << idade[i]
             << " | Gols: " << gols[i] << endl;
    }

    return 0;
}
