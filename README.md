# Signalgenerator

**Plattform:** TwinCAT 3 Build 4026.21
**Sprache:** Strukturierter Text (ST) gemäß IEC 61131-3
**Status:** In Entwicklung

---

## Projektbeschreibung

Wird ergänzt sobald Anforderungen definiert wurden.

---

## Projektstruktur

```
Signalgenerator/
├── PLC/
│   ├── GVLs/          ← Globale Variablenlisten
│   ├── POUs/
│   │   └── FBs/       ← Function Blocks
│   ├── DUTs/          ← Datentypen (ENUM, STRUCT)
│   └── HMI/           ← Visualisierungsdateien (ST-Referenzen)
├── Docs/              ← Dokumentation und Anleitungen
└── README.md
```

---

## Entwicklungsumgebung

| Eigenschaft | Wert |
|---|---|
| IDE | TwinCAT XAE (Visual Studio Shell) |
| Build | TwinCAT 3 Build **4026.21** |
| Sprache | Structured Text (ST) |
| Norm | IEC 61131-3 |

---

## Konventionen

| Präfix | Typ | Beispiel |
|---|---|---|
| `FB_` | Function Block | `FB_Signalgenerator` |
| `PRG_` | Programm | `PRG_Main` |
| `GVL_` | Globale Variable | `GVL_Parameter` |
| `E_` | ENUM | `E_Signaltyp` |
| `ST_` | STRUCT | `ST_Kanalparameter` |
| `VIS_` | Visualisierung | `VIS_Haupt` |
| `g_` | Globale Variable | `g_Freigabe` |
| `i_` | Eingangsvariable | `i_Sollwert` |
| `o_` | Ausgangsvariable | `o_Istwert` |
