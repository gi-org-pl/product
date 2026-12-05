# Result modules editor

> Wyniki: composing the result screen from modules.

**Decision:** **🟢 GO**

Design: [Wyniki](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-255936), [Modules and settings](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-258286), [Compass names](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6627-257227)

## Context
![Every module with its settings](../../../../assets/editor-result-modules.png)

The Wyniki tab shows the result screen as the taker will see it, built from the [result modules](../results/modules/README.md) with sample values.

- **Arranging** - modules are reordered by dragging and added from a menu of the eight types. A quiz has at most one header.
- **Settings** - the gear opens a module's settings: a side panel with a close button on a computer, and one sheet per module on a phone.
- **Same forms as the key table** - a module's settings are the keys of the result module configuration, and the form is built from that table:
  - **Nagłówek** - orientations, Słaby wynik, the button to the leader's website and its text
  - **Ranking** - orientations, Wybór (all or linked to the leader), Grupuj, visible rows, empty text
  - **Pojedyncza oś** - orientation and marker
  - **Oś dwustronna** - axis and marker
  - **Zestaw osi** - axes, Grupuj, marker
  - **Kompas** - X and Y axes, quarter colours, "Nazwy na mapie"
  - **Archetyp** - orientations and Słaby wynik
  - **Cechy** - orientations
  - every module also has "Opis dla uczestnika"
- **Axes in place** - "Edytuj oś" opens the same axis row in a drawer, so axes are changed without leaving the tab.
- **Compass names** - "Nazwy na mapie" edits the full and short name of each quarter and the moderate and extreme names of each pole, on a small compass.

## Opportunity
- The author composes the payoff of the quiz by looking at it, not by reading settings.
- Building forms from the key table means a new module setting appears in the editor without new screen code.
- The modules are the same components as on the real result screen, so what the author sees is what the taker gets.

## Risk
- Sample values can make a weak quiz look convincing; "Wypróbuj" with real answers is the check.
- Eight module types with their settings are a lot to learn; good defaults when adding a module matter more than options.
- A module pointed at an orientation or axis that is later deleted must lose that reference cleanly.

## Decision
GO, as approved by the owner on 2026-12-05. The editor uses the result module record and key table already specified for the result screen, unchanged.
