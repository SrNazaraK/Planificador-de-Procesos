#include <iostream>
#include <fstream>
#include <sstream>
#include <iomanip>
#include <vector>
#include <string>
#include <limits>
#include <algorithm>
#include <filesystem>
#include <chrono> // Añadido para medir tiempo real

using namespace std;
using namespace std::chrono;

// Función para escribir simultáneamente en consola y archivo
void writeBoth(ostream &console, ofstream &file, const string &text) {
    console << text;
    file << text;
}

struct Proceso {
    string id;
    int    ti = 0;   
    int    t  = 0;   
    int    tf = 0;   
    int    T  = 0;   
    int    E  = 0;   
    double I  = 0.0; 
};

void loadData(const string &file, vector<Proceso> &out) {
    ifstream f(file);
    if (!f) {
        cerr << "Error al abrir el archivo: " << file << '\n';
        exit(1);
    }
    string line;
    while (getline(f, line)) {
        if (line.empty()) continue;
        string id, s1, s2;
        stringstream ss(line);
        if (!getline(ss, id, ',') || !getline(ss, s1, ',') || !getline(ss, s2, ',')) continue;
        try {
            Proceso p;
            p.id = id;
            p.ti = stoi(s1);
            p.t  = stoi(s2);
            out.push_back(p);
        } catch (...) {
            continue; 
        }
    }
}

void printResults(const string &title, const vector<Proceso> &v, 
                  double execTime, double &outI, ofstream &outFile) {
    ostringstream buffer;
    buffer << "\n" << title << "\n";
    buffer << "Tiempo de ejecucion del calculo: " << fixed << setprecision(6) << execTime << " ms\n";
    buffer << "| Proceso | ti | t  | tf | T  | E  |   I    |\n";
    buffer << "------------------------------------------------\n";
    
    double sumT = 0, sumE = 0, sumI = 0;
    for (auto p : v) {
        buffer << "| " << setw(7) << left  << p.id  << " | "
               << setw(2) << right << p.ti << " | "
               << setw(2) << p.t   << " | "
               << setw(2) << p.tf  << " | "
               << setw(2) << p.T   << " | "
               << setw(2) << p.E   << " | "
               << setw(6) << fixed << setprecision(4) << p.I << " |\n";
        sumT += p.T; sumE += p.E; sumI += p.I;
    }
    
    size_t n = v.size();
    outI = sumI / n;
    buffer << "Promedios -> T=" << (sumT / n) << "  E=" << (sumE / n) << "  I=" << outI << "\n";

    writeBoth(cout, outFile, buffer.str());
}

vector<Proceso> scheduleNonPreemptive(const vector<Proceso> &proc, bool lifo) {
    size_t n = proc.size();
    vector<Proceso> res = proc;
    vector<bool> done(n, false);
    int clk = 0;
    size_t finished = 0;

    while (finished < n) {
        int idx = -1;
        if (lifo) {
            for (int i = int(n) - 1; i >= 0; --i)
                if (!done[i] && proc[i].ti <= clk) { idx = i; break; }
        } else {
            for (size_t i = 0; i < n; ++i)
                if (!done[i] && proc[i].ti <= clk) { idx = int(i); break; }
        }

        if (idx == -1) {
            int next = numeric_limits<int>::max();
            for (size_t i = 0; i < n; ++i)
                if (!done[i] && proc[i].ti > clk) next = min(next, proc[i].ti);
            clk = next;
            continue;
        }

        done[idx] = true;
        res[idx].tf = clk + proc[idx].t;
        res[idx].T  = res[idx].tf - proc[idx].ti;
        res[idx].E  = res[idx].T  * proc[idx].t;
        res[idx].I  = res[idx].T > 0 ? double(proc[idx].t) / res[idx].T : 0.0;
        clk = res[idx].tf;
        ++finished;
    }
    return res;
}

vector<Proceso> roundRobin(vector<Proceso> proc, int quantum) {
    int clk = 0;
    size_t n = proc.size();
    vector<int> rem(n);
    for (size_t i = 0; i < n; ++i) rem[i] = proc[i].t;

    size_t finished = 0;
    while (finished < n) {
        bool ejecuto = false;
        for (size_t i = 0; i < n; ++i) {
            if (proc[i].ti <= clk && rem[i] > 0) {
                ejecuto = true;
                int ranFor = min(quantum, rem[i]);
                rem[i] -= ranFor;
                clk    += ranFor;

                if (rem[i] == 0) {
                    proc[i].tf = clk;
                    proc[i].T  = proc[i].tf - proc[i].ti;
                    proc[i].E  = proc[i].T  * proc[i].t;
                    proc[i].I  = proc[i].T  > 0 ? double(proc[i].t) / proc[i].T : 0.0;
                    ++finished;
                }
            }
        }
        if (!ejecuto) {
            int next = numeric_limits<int>::max();
            for (size_t i = 0; i < n; ++i)
                if (rem[i] > 0) next = min(next, proc[i].ti);
            clk = next;
        }
    }
    return proc;
}

int main() {
    const filesystem::path baseDir = filesystem::path(__FILE__).parent_path();
    const filesystem::path outputPath = baseDir / "output.txt";
    const filesystem::path dataPath = baseDir / "data" / "Datos.csv";

    ofstream outFile(outputPath);
    int quantum;
    cout << "Ingrese el quantum para Round Robin: ";
    cin >> quantum;

    vector<Proceso> procesos;
    loadData(dataPath.string(), procesos);

    double iF, iL, iR;

    // Ejecución y Medición FIFO
    auto s1 = high_resolution_clock::now();
    auto resF = scheduleNonPreemptive(procesos, false);
    auto e1 = high_resolution_clock::now();
    printResults("RESULTADOS FIFO", resF, duration<double, milli>(e1 - s1).count(), iF, outFile);

    // Ejecución y Medición LIFO
    auto s2 = high_resolution_clock::now();
    auto resL = scheduleNonPreemptive(procesos, true);
    auto e2 = high_resolution_clock::now();
    printResults("RESULTADOS LIFO", resL, duration<double, milli>(e2 - s2).count(), iL, outFile);

    // Ejecución y Medición RR
    auto s3 = high_resolution_clock::now();
    auto resR = roundRobin(procesos, quantum);
    auto e3 = high_resolution_clock::now();
    printResults("RESULTADOS ROUND ROBIN", resR, duration<double, milli>(e3 - s3).count(), iR, outFile);

    // Ganador
    double mejor = max({iF, iL, iR});
    string win = (mejor == iF) ? "FIFO" : (mejor == iR) ? "Round Robin" : "LIFO";
    
    ostringstream fin;
    fin << "\n========================================\n";
    fin << "EL MEJOR ALGORITMO ES: " << win << " (I=" << mejor << ")\n";
    fin << "========================================\n";
    writeBoth(cout, outFile, fin.str());

    return 0;
}