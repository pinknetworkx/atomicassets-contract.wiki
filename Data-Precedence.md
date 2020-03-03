# Data Precedence

Assets have both an immutable and a mutable data field. These field can define the same attributes multiple times, in which case **immutable data > mutable data**.

Asset can also reference a preset. Presets only have immutable data. If the preset and the asset define the same attribute multiple times, it's **preset data > asset data**

So overall, it's **immutable preset > immutable asset > mutable asset**.