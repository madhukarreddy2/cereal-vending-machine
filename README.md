# Cereal-Bag Vending Machine — Full Machine Design

A complete vending machine designed from scratch to dispense **1 lb cereal bags** (≈ 13 × 15 in)
— a full electromechanical product: cabinet, **6 shelves × 4 racks**, coil/auger dispensing,
multi-tender **payment system**, and a **curved anti-burst delivery chute** so bags don't split
when they drop from the top shelf.

| Full machine (iso) | Front | Right | Section (internal racks + chute) |
|---|---|---|---|
| ![](images/3D/vend_iso.png) | ![](images/2D/vend_front.png) | ![](images/2D/vend_right.png) | ![](images/2D/vendsec_front.png) |

---

## Design requirements (as specified)
| Requirement | Solution |
|---|---|
| Dispense 1 lb cereal bags (~13×15 in) | Wide rack pitch + helical coil per lane |
| 6 shelves × 4 racks = 24 lanes | Modular shelf trays, motor/coil-driven |
| Cash + card + tap payment | Integrated payment panel (bill/coin, card reader, NFC tap) |
| Bags must not burst on drop | **Curved delivery chute** slows & guides the fall |
| Smooth feed as product advances | **Sliding rack** mechanism feeds bags forward |

## Subassemblies (each modeled separately)
| Subassembly | File | Notes |
|---|---|---|
| Main cabinet & shelves | `cad/vending_machine.py` | 6 shelves, sheet-metal cabinet |
| Section view | `cad/vending_machine_section.py` | Shows internal racks + chute |
| Cereal-bag tray / rack | `cad/cereal_bag_tray.py` | Sliding feed tray |
| Dispensing coil | `cad/cereal_dispenser.py`, `cad/cereal_bag_dispenser.py` | Helical auger per lane |
| Curved anti-burst chute | `cad/chute_bin.py` | Curved drop path + collection bin |
| Payment panel | `cad/payment_panel.py` | Cash / card / tap |
| 2D drawings | `*_drawing.py` | Dimensioned sheets |

## Engineering features
- **Drop-energy management:** curved chute converts a vertical free-fall into a guided slide,
  limiting impact velocity so bags don't burst — the core design ask.
- **Sliding-rack feed:** product advances smoothly as each bag is dispensed.
- **Modular lanes:** 24 independently-driven coils, serviceable per shelf.
- **Multi-tender payment:** cash, card, and contactless tap in one panel.

## Repository layout
```
cad/        cabinet, shelves, trays, coils, chute, payment panel (*.py + *.FCStd)
images/3D/  full machine + section isometrics
images/2D/  front, right, section
BOM.md      bill of materials
```

## Reproduce
```bash
freecadcmd cad/vending_machine.py          # build the cabinet
freecadcmd cad/vending_machine_section.py  # internal section view
```

---
*Designed by **Madhukar Reddy Janga** — Mechanical Design Engineer.*
