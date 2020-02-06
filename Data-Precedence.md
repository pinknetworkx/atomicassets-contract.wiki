# Data Precedence

Each asset references a preset. Both the asset itself and the referenced preset have an immutable and a mutable data field. These field can define the same attributes multiple times, in which case firstly **asset data > preset data** and secondly **immutable data > mutable data**.

So overall, it's **immutable asset > mutable asset > immutable preset > mutable preset**.