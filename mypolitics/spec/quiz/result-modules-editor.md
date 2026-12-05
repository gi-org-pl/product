# Result modules editor

> Technical specification of the Wyniki tab: the module canvas, adding and removing modules, their settings, the axis drawer and the compass names.

Docs: [Result modules editor](../../docs/modules/quiz/editor/result-modules-editor.md). | Design: [Figma](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-258286)

![Every module with its settings](../../assets/editor-result-modules.png)

## Kind
Front-end

## Scope
How an author composes the result screen. The record, its keys, defaults and validation are the results configuration's and are reused unchanged; this spec says how the editor shows and edits them.

## Data
| Input | Data | Rules |
|---|---|---|
| Result modules | Module records of the draft | Ordered by position |
| Key table | The results configuration's | Builds every settings form |
| Sample values | Generated per module | Only for the canvas |

## Behaviour

### Canvas
| Case | Behaviour |
|---|---|
| Shown | Each module drawn by the real result component with sample values, in order, with a grip, its title (edited in place where the type has one) and a gear |
| Reorder | Drag or keyboard |
| Gear | Selects the module (highlight) and opens its settings |
| Empty | "Dodaj moduł" and a short line of what modules are |
| A module points at nothing yet | Drawn in its empty state |

### Adding and removing
| Case | Behaviour |
|---|---|
| "Dodaj moduł" | The eight types with an icon and one line each; a header only when the quiz has none |
| Added | Placed at the end with the key table defaults and opened |
| "Usuń moduł" | The shared confirm modal |

### Settings (from the key table)
| Type | Settings |
|---|---|
| Nagłówek | Orientacje (by kind or one by one), Słaby wynik (brak dopasowania / pokaż lidera), "Przycisk do strony lidera" + Tekst przycisku (uses the orientation's website), Opis dla uczestnika |
| Ranking | Orientacje, Wybór (wszystkie / powiązane z liderem), Grupuj (bez grup / kategoriami), Widoczne wiersze, Tekst gdy pusto, Opis |
| Pojedyncza oś | Orientacja, Znacznik (value or off), Opis |
| Oś dwustronna | Oś, "Edytuj oś", Znacznik, Opis |
| Zestaw osi | Osie (add, remove), Grupuj, Znacznik, "Edytuj osie", Opis |
| Kompas | Oś X, Oś Y (compass axes of the matching type), Kolory ćwiartek, "Nazwy na mapie", "Edytuj osie", Opis |
| Archetyp | Orientacje, Słaby wynik, Opis |
| Cechy | Orientacje, Opis |

| Case | Behaviour |
|---|---|
| Computer | A side panel "Ustawienia: {type}" with the module icon and close |
| Phone | One sheet per module |
| Orientations picked "by kind" | All orientations of that kind, now and added later |
| A value the key table refuses | The field shows its error; nothing is written |

### Axis drawer
"Edytuj oś" / "Edytuj osie" opens a drawer with the same axis row as Podstawy ([base configuration](./base-configuration.md)) and the same picker. Changes are the axis's, everywhere.

### Compass names
| Case | Behaviour |
|---|---|
| "Nazwy na mapie" | A small compass; for each quarter a full and a short name; for each pole a moderate and an extreme name |
| Empty name | The result screen falls back to its default |

## Invalid and edge input
| Input | Behaviour |
|---|---|
| An orientation or axis used by a module is deleted | Removed from the module; the module shows its empty state and "Do uzupełnienia" lists it when the module needs it |
| A compass with the same axis on X and Y | Refused |
| More than 50 modules | Soft limit warning |

## Dependencies
- Relies on: the results configuration (record and key table), the result modules, [orientations](./orientations.md), [base configuration](./base-configuration.md).
