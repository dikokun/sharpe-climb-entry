# Constant retune

Retuned strategy constants across anchor, challenger, drift phases, execution,
index, joint book, pair and trend level. No structural change: same modules,
same interfaces, only numeric constants moved.

Local public-sample backtest against head: delta +0.409, margin 0.335,
costs pass, delta_stress +0.204. Split-half deltas +0.420 and +0.415.
