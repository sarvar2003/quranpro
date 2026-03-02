[![PyPI version](https://img.shields.io/pypi/v/your-package-name.svg)](https://pypi.org/project/quranpro/)
[![Python Versions](https://img.shields.io/pypi/pyversions/your-package-name.svg)](https://pypi.org/project/quranpro/)
[![License](https://img.shields.io/pypi/l/your-package-name.svg)](https://pypi.org/project/quranpro/)
# QuranPro

Bismillahi Rohmanir Rohim. This is a professional Quran API for Python. You can get ayahs in their original form and get translations in 9 different languages. Also, you can get recitations by the 5 top reciters of the Quran. Please notify me if you find any bugs or inconveniences. If you find the package helpful, make dua for me. Barakallahu Feek. 

## Installation

```bash
pip install quranpro
```

## Usage

```
from quranpro import Quran
from quranpro.core import load_quran

Quran = Quran()
load_quran(Quran)

# Get any ayah from the Quran by surah and ayah number
ayah = Quran.get_ayah(1,1)

# Get translations in 9 languages. (Try Quran.get_metadata() for available recitations and translations )
ayah.get_translation(langugage='uz')

# Get recitation for the ayah 
ayah.get_recitation(reciter='alafasy') # Reciter is optional. By default it is Mishary Rashid Alafasy

# Get ayah metadata: The number of ayah, text length, number of words and weather it is sajda ayah or not.
ayah.get_metadata()

```
