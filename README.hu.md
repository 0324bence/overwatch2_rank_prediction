# Overwatch 2 Rangszint Előrejelzés

[![lang](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/0324bence/overwatch2_rank_prediction/blob/master/README.md)

[![nbviewer](https://img.shields.io/badge/Megnyitás-nbviewer-orange?logo=jupyter&logoColor=white)](https://nbviewer.org/github/0324bence/overwatch2_rank_prediction/blob/master/NEPTUN_mestint_project.ipynb) [![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/) [![Status](https://img.shields.io/badge/Státusz-Done-green.svg)]()

## Áttekintés

Elárulják egy hős átlagos harci statisztikái, hogy a játékosok melyik rangsorolt szinten játszanak?

Ez a projekt egy **egyetemi Mesterséges intelligencia (gépi tanulás) kurzus** keretében készült, és egy **7 osztályos osztályozási feladatot** old meg: az Overwatch 2 hőseinek játékbeli mutatói és szerepköre alapján jelzi előre a **`Skill Tier` (rangszint)** kategóriát (`Bronze`–`Grandmaster`) 4 Competitive szezon adatain (`1440` nyers sor, ebből `1008` tisztított Competitive rekord). Időrendi tanító/teszt felosztással (`Season 1–3` tanítás, `Season 4` tesztelés) és a hősök saját átlagától mért eltérésekkel bővített, hangolt **`DecisionTreeClassifier`** modellel **48,65%-os Accuracy**, **0,4807-es Macro F1** és **84,17%-os ±1 rangon belüli pontosság** érhető el — ez több mint 3,4-szerese a baseline (`14,29%`) pontosságának.

## Vizsgált kulcskérdések

- **Rang-trendek szerepkörönként:** Hogyan változnak a főbb mutatók (`Win Rate, %`, `Pick Rate, %`, `Deaths / 10min`, `Objective Time / 10min`) `Bronze`-tól `Grandmaster`-ig a `Tank`, `Damage` és `Support` szerepkörökben?
- **Hős-eltérések szerepe (Feature Engineering):** Miért korlátozott a nyers statisztikákon tanított döntési fa teljesítménye (`29,73%` Accuracy), és mennyit javít rajta a hősök tanítóhalmazon mért átlagától való eltérések hozzáadása (`48,65%` Accuracy)?
- **Szezonok közötti általánosítás és hibaminták:** Mennyire működnek a `Season 1–3` alapján tanult szabályok a `Season 4` adathalmazon, és hogyan befolyásolják a pontosságot a szomszédos rangok átfedései (`Master` vs. `Grandmaster`), a balansz-változtatások vagy egy új hős (`Lifeweaver`) megjelenése?

## A Notebook megtekintése

Ha a GitHub nem jelenítené meg megfelelően a diagramokat vagy a nagyobb kimeneteket, a teljes notebook közvetlenül megtekinthető az **[nbviewer](https://nbviewer.org/github/0324bence/overwatch2_rank_prediction/blob/master/NEPTUN_mestint_project.ipynb)** felületén.

## Adathalmaz

Az elemzés a Kaggle [Overwatch 2 Statistics](https://www.kaggle.com/datasets/mykhailokachan/overwatch-2-statistics) adathalmazán (`Season 1–4` Competitive és `Quick Play` Overbuff statisztikák) alapul. A CSV-fájlok a `python download_data.py` parancs futtatásával tölthetők le a `data/` mappába.
