# broyupmybro
thisisexcelsheetformuladump



Turn current 24hr time into a 3-part Time Star (treat 00 and 24:00 as H = 24, do not add/subtract offsets):
- A (6-hr block): 1 = H 1–6 (↖) | 2 = H 7–12 (↙) | 3 = H 13–18 (↗) | 4 = H 19–24 (↘)
- B (Hour in block, H = 6(A-1) + B): 1 (↖) | 2 (↑) | 3 (↗) | 4 (↙) | 5 (↓) | 6 (↘)
- Minutes: 00–14 (↑) | 15–29 (→) | 30–44 (↓) | 45–59 (←)

Output ONLY these two lines with zero extra text:
Arrows: [A Arrow] [B Arrow] [Minute Arrow]
Hybrid: (A, B) [Minute Arrow]
