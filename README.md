# Python Learning — Legal-Tech Systems & Practice Projects

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![OOP](https://img.shields.io/badge/Focus-Object--Oriented%20Programming-informational)
![Legal-Tech](https://img.shields.io/badge/Domain-Legal--Tech-informational)

Python projects by **Kundan Kumar Yadav** — a B.A. LL.B. student building toward
corporate/commercial law and legal engineering. The featured work models real
legal workflows in object-oriented Python: contract lifecycle management (CLM),
legal case management, contract-status validation, and contract red-flag
extraction. The rest of the repository is the practice trail behind it —
small CLI programs and games written while learning Python fundamentals.

> **About the author:** 2nd-year B.A. LL.B. student at Yashwantrao Chavan Law
> College (YCLC), Pune (graduating 2030), based in PCMC, Pune. Focused on
> corporate/commercial law, contract drafting, and legal-tech / legal
> engineering. Harvey Level 1 Legal Engineer certified (Oct 2026). Open to
> corporate law & legal-tech internships.

## Featured: Legal-Tech Systems

All in [`Legal_tech_python_projects/`](Legal_tech_python_projects/):

| System | File | What it does |
|---|---|---|
| **Contract / NDA / Lease (CLM model)** | [`Contract_NDA_Agreement_OOP.py`](Legal_tech_python_projects/Contract_NDA_Agreement_OOP.py) | `Contract` base class with `NDA` (confidentiality period) and `LeaseAgreement` (property address) subclasses — inheritance + polymorphic `display_contract()` |
| CLM demo runner | [`Contract_NDA_Agreement_OOP_2.py`](Legal_tech_python_projects/Contract_NDA_Agreement_OOP_2.py) | Builds sample contracts (CON-001, NDA-002, LEASE-003) and prints each through the shared interface |
| **Legal Case Management** | [`legal_OOP.py`](Legal_tech_python_projects/legal_OOP.py) | `LegalCase` base class with `CriminalCase` (offence) and `CorporateCase` (company details) subclasses |
| Case demo runner | [`legal_case_oop.py`](Legal_tech_python_projects/legal_case_oop.py) | Creates sample cases across courts and displays them |
| Contract status validation | [`encapsulatation_oop_legal.py`](Legal_tech_python_projects/encapsulatation_oop_legal.py) | Encapsulation via `@property` — status setter only accepts `Pending / Active / Expired / Terminated` and rejects invalid transitions |
| Contract red-flag extractor | [`legal_ai_task_extract.py`](Legal_tech_python_projects/legal_ai_task_extract.py) | Scans contract text sentence-by-sentence for risk keywords (e.g. *breach*, *liability*) and flags the matching clauses |

Also in the folder: [`Car.py`](Legal_tech_python_projects/Car.py) +
[`oop.py`](Legal_tech_python_projects/oop.py) — the general OOP inheritance
exercise (`Car` → `ElectricCar` / `SportsCar`) the legal models grew out of,
plus a few earlier working copies of the case-management files
(`legal_oop_first_half.py`, `legal_oop_second.py`, `legal_oop_second_half.py`)
kept as-is from the original learning sessions.

## Practice Projects

[`python_projects/`](python_projects/) holds 33 small standalone scripts from
learning Python fundamentals — control flow, loops, functions, dictionaries,
and the `random` / `time` modules. Highlights:

- **CLI systems:** [`banking_system.py`](python_projects/banking_system.py)
  (balance / deposit / withdraw menu),
  [`Shopping_cart_system.py`](python_projects/Shopping_cart_system.py),
  [`concession_stand_program.py`](python_projects/concession_stand_program.py),
  [`login_attempt_tracker.py`](python_projects/login_attempt_tracker.py),
  [`attendance_checker.py`](python_projects/attendance_checker.py)
- **Games:** [`quiz_game.py`](python_projects/quiz_game.py),
  [`hangman_game.py`](python_projects/hangman_game.py),
  [`number_guessing_game.py`](python_projects/number_guessing_game.py),
  [`rock_paper_scissors.py`](python_projects/rock_paper_scissors.py),
  [`madlibs_game.py`](python_projects/madlibs_game.py)
- **Utilities & calculators:** [`calculator.py`](python_projects/calculator.py),
  [`compound_interest_calc.py`](python_projects/compound_interest_calc.py),
  [`bmi_calc.py`](python_projects/bmi_calc.py),
  [`currency_converter.py`](python_projects/currency_converter.py),
  [`encryption_program🔑.py`](python_projects/encryption_program%F0%9F%94%91.py)
  (substitution-cipher encrypt/decrypt),
  [`word analyzer.py`](python_projects/word%20analyzer.py)

Full index with a one-line description of every script:
[`python_projects/README.md`](python_projects/README.md).

## Tech

- **Language:** Python 3 (standard library only — no external dependencies)
- **Concepts:** classes & objects, inheritance, polymorphism, encapsulation
  (`@property` validation), functions, loops, dictionaries, string handling
- **Wider stack:** SQL, TypeScript, IRAC legal research

## How to Run

No installation or dependencies needed — just Python 3. Run the featured
legal-tech demos from inside their folder (the runners import the model files
next to them):

```bash
cd Legal_tech_python_projects
python Contract_NDA_Agreement_OOP_2.py   # CLM: Contract / NDA / Lease demo
python legal_case_oop.py                 # Legal case management demo
python encapsulatation_oop_legal.py      # Contract status validation demo
python legal_ai_task_extract.py          # Contract red-flag extractor
```

Practice scripts run the same way, e.g. `python python_projects/quiz_game.py`
(most prompt for input in the terminal).

## Repository Structure

```
python-learning/
├── Legal_tech_python_projects/   # Featured legal-tech OOP systems (CLM, case management)
├── python_projects/              # 33 practice scripts + full index (python_projects/README.md)
└── README.md                     # This file
```

## More Work

- 🌐 Portfolio: [kundanky.vercel.app](https://kundanky.vercel.app)
- 🤖 Keplix AI (AI YouTube summarizer): [keplixai.vercel.app](https://keplixai.vercel.app)
- 🗄️ sql-code — offline SQL editor for Android (see GitHub profile)
- 💼 LinkedIn: [linkedin.com/in/kundanky](https://www.linkedin.com/in/kundanky)

## Author

**Kundan Kumar Yadav** — B.A. LL.B. (2nd year), Yashwantrao Chavan Law College,
Pune · Corporate/commercial law, contract drafting & legal-tech ·
Harvey Level 1 Legal Engineer (Oct 2026) · Open to corporate law & legal-tech
internships.

[GitHub](https://github.com/kundanky) · [Portfolio](https://kundanky.vercel.app) · [LinkedIn](https://www.linkedin.com/in/kundanky)
