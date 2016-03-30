Transfer Learning Experiments
=============================

We try to train our model on a task with a lot of data, then try to apply it
to a task with smaller dataset.  The final goal is to train a universal model
for sentence-based semantic reasoning...

Ubuntu Dialog RNN on Anssel
---------------------------

Train RNN on Ubuntu Dialog, apply it in other contexts...

Our base model is 10648965.arien.ics.muni.cz.0rn8_tAs2_d0i0 - 80-token RNN
of tdot sdim=2 pdim=1:

	({"Ddim": "2", "batch_size": "128", "dropout": "0", "dropoutfix_inp": "0", "dropoutfix_rec": "0", "e_add_flags": "True", "embdim": "300", "inp_e_dropout": "0", "inp_w_dropout": "0", "l2reg": "0.0001", "loss": "binary_crossentropy", "mlpsum": "sum", "pact": "tanh", "pdim": "1", "project": "True", "ptscorer": "<function dot_ptscorer at 0xcf05a28>", "rnn": "<class 'keras.layers.recurrent.GRU'>", "rnnact": "tanh", "rnnbidi": "True", "rnnbidi_mode": "sum", "rnninit": "glorot_uniform", "rnnlevels": "1", "sdim": "2"})

The retraining on anssel looks like:

	{"Ddim": "2", "balance_class": "True", "batch_size": "64", "dropout": "0.5", "dropoutfix_inp": "0", "dropoutfix_rec": "0", "e_add_flags": "True", "embdim": "300", "epoch_fract": "0.25", "fix_layers": "[]", "inp_e_dropout": "0.5", "inp_w_dropout": "0", "l2reg": "0.0001", "loss": "<function ranknet at 0xca41c80>", "mlpsum": "sum", "nb_epoch": "16", "pact": "linear", "pdim": "1", "project": "True", "ptscorer": "<function dot_ptscorer at 0xca41578>", "rnn": "<class 'keras.layers.recurrent.GRU'>", "rnnact": "tanh", "rnnbidi": "True", "rnnbidi_mode": "sum", "rnninit": "glorot_uniform", "rnnlevels": "1", "sdim": "2"}

(Therefore, classes are balanced; different loss function is used.)

For now, our target is yodaqa/curatedv2.

### pact=linear

Baseline (AnsselRNN) trained on yodaqa only, with dropout 1/2 and pact=linear (we forgot this in a few followup experiments) - TODO

16x uay10648965rn8_i12d12 (pact=tanh missing!) - 0.406567 (95% [0.396726, 0.416408]):

```
10720680.arien.ics.muni.cz.uay10648965rn8_i12d12 etc.
[0.434111, 0.425123, 0.440753, 0.402140, 0.405344, 0.385531, 0.400927, 0.419800, 0.385345, 0.393832, 0.422197, 0.429121, 0.394412, 0.387759, 0.394547, 0.384130, ]
```

This is a significant improvement!  Note that a typical behavior is
initial very low val MRR which then however recovers quickly.

16x uay10648965rn8_i23d23 (pact=tanh missing!) - 0.375708 (95% [0.357788, 0.393628]):

```
10720664.arien.ics.muni.cz.uay10648965rn8_i23d23 etc.
[0.391461, 0.380260, 0.366748, 0.322265, 0.418886, 0.324551, 0.356732, 0.367108, 0.364346, 0.356275, 0.402762, 0.410457, 0.454514, 0.375668, 0.379674, 0.339624, ]
```

16x uay10648965rn8_i23d23_bce (pact=tanh missing!) (loss binary crossentropy, i.e. without changing the loss compared to Ubuntu) - 0.354747 (95% [0.323420, 0.386074]):

```
10720697.arien.ics.muni.cz.uay10648965rn8_i23d23_bce etc.
[0.428772, 0.376948, 0.424435, 0.372013, 0.348488, 0.351694, 0.343715, 0.279636, 0.408026, 0.175946, 0.328287, 0.355549, 0.366263, 0.348897, 0.406161, 0.361124, ]
```

(the sharp initial dip in val mrr still occurs).

12x ``uay10648965rn8_i23d23_ef8`` (pact=tanh missing!) (epoch_fract=1/8, based on observations of overfitting behavior) - 0.364901 (95% [0.341884, 0.387918]):

```
10720738.arien.ics.muni.cz.uay10648965rn8_i23d23_ef8 etc.
[0.438845, 0.401883, 0.397337, 0.334052, 0.354876, 0.326908, 0.360647, 0.369588, 0.375161, 0.384821, 0.329601, 0.305097, ]
```

### pact=tanh

Models below have been retrained with pact=tanh as it should be.

Baseline (AnsselRNN) trained on yodaqa only, with dropout 0 ay_1rnnd0_s2p1tdot - 0.332909 (95% [0.317992, 0.347826]):

Baseline (AnsselRNN) trained on yodaqa only, with dropout 1/2 ay_1rnn_i12d12_s2p1tdot - 0.351717 (95% [0.343524, 0.359910]).

8x (TODO 8 more, then update paper) Transfer learning baseline (trained on yodaqa only), dropout 4/5 like normal config ay_1rnn_i45d45_s2p1tdot - 0.350665 (95% [0.336821, 0.364508]):

```
10783017.arien.ics.muni.cz.ay_1rnn_i45d45_s2p1tdot etc.
[0.348711, 0.317360, 0.363682, 0.342676, 0.358955, 0.377087, 0.354354, 0.342493, ]
```

16x 10811065.arien.ics.muni.cz.fay_1rnn_i45d45_s2p1tdot:

| rnn                      | 0.416619    | 0.362691 | 0.212844 | 0.291209 | ``inp_e_dropout=4/5`` ``dropout=4/5`` ``pact='tanh'`` ``ptscorer=B.dot_ptscorer`` ``sdim=2`` ``pdim=1``
|                          |±0.034087    |±0.009861 |±0.003946 |±0.008295 |

12x uay10648965rn8_i12d12t - 0.423714 (95% [0.401674, 0.445754]):

```
10736960.arien.ics.muni.cz.uay10648965rn8_i12d12t etc.
[0.400878, 0.384704, 0.443747, 0.452339, 0.404232, 0.412879, 0.432941, 0.432817, 0.343167, 0.469059, 0.445414, 0.462392, ]
```

(this also solves the sharp initial dip in val mrr).

16x uay10648965rn8_i23d23t - 0.393816 (95% [0.373901, 0.413730]):

```
10737066.arien.ics.muni.cz.uay10648965rn8_i23d23t etc.
[0.394896, 0.359615, 0.426518, 0.408441, 0.368428, 0.431601, 0.353829, 0.298714, 0.406918, 0.399931, 0.385726, 0.402983, 0.408956, 0.375196, 0.407691, 0.471606, ]
```

16x uay10648965rn8_i0d0t - 0.471582 (95% [0.454885, 0.488279]):

```
10776891.arien.ics.muni.cz.uay10648965rn8_i0d0t etc.
[0.465015, 0.448980, 0.479760, 0.478839, 0.424187, 0.513608, 0.553039, 0.454582, 0.443496, 0.429073, 0.468391, 0.457913, 0.480083, 0.506280, 0.467149, 0.474921, ]
```

4x (TODO 16x) uay10648965rn8_i0d0t_rmsprop - 0.493405 (95% [0.470097, 0.516714]):

```
10785252.arien.ics.muni.cz.uay10648965rn8_i0d0t_rmsprop etc.
[0.495191, 0.487384, 0.475401, 0.515646, ]
```

**Learned:** Transfer learning dramatically improves model, we are probably training the RNN model really powerfully!
But very importantly, the trained weights either are or aren't conditioned to deal with dropout - originally trained model must retain dropout.

What is we disable retraining of some pieces?  It's not helpful...

1x "fix_layers": "['emb']" - 0.518032

1x "fix_layers": "['emb', 'rnnf', 'rnnb']" - 0.455826

1x "fix_layers": "['emb', 'proj']" - 0.494696

1x "fix_layers": "['rnnf', 'rnnb']" - 0.471188

**wang:** baseline MRR 0.842155

8x uaw10648965rn8_i0d0t_rmsprop - 0.872871 (95% [0.868261, 0.877481]):

```
10785261.arien.ics.muni.cz.uaw10648965rn8_i0d0t_rmsprop etc.
[0.878205, 0.873077, 0.869231, 0.870147, 0.866667, 0.866667, 0.875641, 0.883333, ]
```

### Reproducing with transfer.py

We have trouble reproducing the 0.471582 result with updated transfer.py.
NOTE: 10649016 in these job names really means 10648965 - we use the
rnn--23fa2eff7cda310d weights, not a51 weights.

All jobs below include ``adapt_ubuntu=True`` implicitly.

Baseline (also having spad=80):

	{"Ddim": "2", "balance_class": "True", "batch_size": "64", "dropout": "0", "dropoutfix_inp": "0", "dropoutfix_rec": "0", "e_add_flags": "True", "embdim": "300", "epoch_fract": "0.25", "fix_layers": "[]", "inp_e_dropout": "0", "inp_w_dropout": "0", "l2reg": "0.0001", "loss": "<function ranknet at 0x9ff6230>", "mlpsum": "sum", "nb_epoch": "16", "pact": "tanh", "pdim": "1", "project": "True", "ptscorer": "<function dot_ptscorer at 0x9feeaa0>", "rnn": "<class 'keras.layers.recurrent.GRU'>", "rnnact": "tanh", "rnnbidi": "True", "rnnbidi_mode": "sum", "rnninit": "glorot_uniform", "rnnlevels": "1", "sdim": "2"}

Reproducing with:

6x ``uay10649016rnnd0_bal_bs64`` ``batch_size=64`` - 0.405369 (95% [0.384242, 0.426495]):

	{"Ddim": "2", "balance_class": "True", "batch_size": "64", "dropout": "0", "dropoutfix_inp": "0", "dropoutfix_rec": "0", "e_add_flags": "True", "embdim": "300", "epoch_fract": "0.25", "fix_layers": "[]", "inp_e_dropout": "0", "inp_w_dropout": "0", "l2reg": "0.0001", "loss": "<function ranknet at 0xb34da28>", "mlpsum": "sum", "nb_epoch": "16", "nb_runs": "3", "opt": "adam", "pact": "tanh", "pdim": "1", "project": "True", "ptscorer": "<function dot_ptscorer at 0xb34d758>", "rnn": "<class 'keras.layers.recurrent.GRU'>", "rnnact": "tanh", "rnnbidi": "True", "rnnbidi_mode": "sum", "rnninit": "glorot_uniform", "rnnlevels": "1", "sdim": "2"}

```
10844362.arien.ics.muni.cz.uay10649016rnnd0_bal_bs64 etc.
[0.394852, 0.446976, 0.394852, 0.387728, 0.394852, 0.412951, ]
```
8x ``uay10649016rnnd0_bal`` ``balance_class=True`` - 0.419230 (95% [0.395379, 0.443081]):

```
10844363.arien.ics.muni.cz.uay10649016rnnd0_bal etc.
[0.394852, 0.414324, 0.394852, 0.439570, 0.394852, 0.473074, 0.394852, 0.447466, ]
```
8x uay10649016rnnd0 - 0.413023 (95% [0.391403, 0.434643]):

```
10844364.arien.ics.muni.cz.uay10649016rnnd0 etc.
[0.394852, 0.442428, 0.394852, 0.455617, 0.394852, 0.439347, 0.394852, 0.387382, ]
```

8x uay10649016rnn_i12d12 - 0.392595 (95% [0.385837, 0.399354]):

```
10844365.arien.ics.muni.cz.uay10649016rnn_i12d12 etc.
[0.394852, 0.407950, 0.394852, 0.381887, 0.394852, 0.380351, 0.394852, 0.391167, ]
```

16x R8_uay10649016rnnd0_bal - 0.424583 (95% [0.407953, 0.441213]):

```
10846044.arien.ics.muni.cz.R8_uay10649016rnnd0_bal etc.
[0.394852, 0.437152, 0.394852, 0.449015, 0.394852, 0.445558, 0.394852, 0.477646, 0.394852, 0.448559, 0.394852, 0.471816, 0.394852, 0.461064, 0.394852, 0.443704, ]
```

16x R8_uay10649016rnnd0_bal_adaptF - 0.436658 (95% [0.426948, 0.446367]):

```
10846045.arien.ics.muni.cz.R8_uay10649016rnnd0_bal_adaptF etc.
[0.422342, 0.438729, 0.422342, 0.450851, 0.422342, 0.423810, 0.422342, 0.463053, 0.422342, 0.477556, 0.422342, 0.453520, 0.422342, 0.462072, 0.422342, 0.438196, ]
```

16x R8_uay10649016rn80d0_bal - 0.435047 (95% [0.415988, 0.454106]):

```
10846046.arien.ics.muni.cz.R8_uay10649016rn80d0_bal etc.
[0.400210, 0.468906, 0.400210, 0.478233, 0.400210, 0.451514, 0.400210, 0.474760, 0.400210, 0.488235, 0.400210, 0.471804, 0.400210, 0.453362, 0.400210, 0.472254, ]
```

1x R8_uay10649016rnnd0_bal_rmsprop - 0.394852 (95% [nan, nan]):

```
10846089.arien.ics.muni.cz.R8_uay10649016rnnd0_bal_rmsprop etc.
[0.394852, ]
```

Ubuntu Dialog attn1511 on Anssel
--------------------------------

### cdim=1/2

Our base model is ``10649016.arien.ics.muni.cz.a51d0_sCdot_c12`` - 160(?)-token attn1511 no-dropout cdim=1/2 ptscorer=B.dot_ptscorer sdim=1/2:

        RunID: attn1511--56ec61ba4b2fffb5  ({"Ddim": "2", "adim": "0.5", "attn_mode": "sum", "batch_size": "192", "cdim": "0.5", "cfiltlen": "3", "cnnact": "tanh", "cnninit": "glorot_uniform", "dropout": "0", "e_add_flags": "True", "embdim": "300", "focus_act": "softmax", "inp_e_dropout": "0", "l2reg": "0.0001", "loss": "binary_crossentropy", "mlpsum": "sum", "pool_layer": "<class 'keras.layers.convolutional.MaxPooling1D'>", "project": "True", "ptscorer": "<function dot_ptscorer at 0xd9fa050>", "rnn": "<class 'keras.layers.recurrent.GRU'>", "rnnact": "tanh", "rnnbidi": "True", "rnnbidi_mode": "sum", "rnninit": "glorot_uniform", "rnnlevels": "1", "sdim": "0.5"})

The retraining on anssel looks like:

	{"Ddim": "2", "adim": "0.5", "attn_mode": "sum", "balance_class": "True", "batch_size": "64", "cdim": "0.5", "cfiltlen": "3", "cnnact": "tanh", "cnninit": "glorot_uniform", "dropout": "0", "dropoutfix_inp": "0", "dropoutfix_rec": "0", "e_add_flags": "True", "embdim": "300", "epoch_fract": "0.25", "fix_layers": "[]", "focus_act": "softmax", "inp_e_dropout": "0", "inp_w_dropout": "0", "l2reg": "0.0001", "loss": "<function ranknet at 0xcc0b230>", "mlpsum": "sum", "nb_epoch": "16", "pool_layer": "<class 'keras.layers.convolutional.MaxPooling1D'>", "project": "True", "ptscorer": "<function dot_ptscorer at 0xcc04aa0>", "rnn": "<class 'keras.layers.recurrent.GRU'>", "rnnact": "tanh", "rnnbidi": "True", "rnnbidi_mode": "sum", "rnninit": "glorot_uniform", "rnnlevels": "1", "sdim": "0.5"}

(Therefore, classes are balanced; different loss function is used.)

For now, our target is yodaqa/curatedv2.

Basically always, the best epoch is the first one (i.e. after 1/4 of dataset!).

Baseline (without pretraining) - TODO

2x inp_e_dropout=0 dropout=0 cdim=1/2 ptscorer=B.dot_ptscorer sdim=1/2 (attn1511--2045af5185f9a68a, attn1511--7d0d91aacf3fd15c) - [0.445205, 0.39]

1x inp_e_dropout=0 dropout=0 cdim=1/2 ptscorer=B.dot_ptscorer sdim=1/2 "fix_layers=['emb']" (attn1511-f6db6998c0117eb) - 0.409512

1x above + "fix_layers=['emb', 'rnnf', 'rnnb']" (attn1511--2eaab74e1f83ef7c) - 0.443038

1x above + rmsprop attn1511-db7b6f8014ed1e - 0.503849 (in fifth epoch! less overfit?)

8x uay10649016a51d0_rmsprop - 0.503346 (95% [0.486315, 0.520376]):

```
10785304.arien.ics.muni.cz.uay10649016a51d0_rmsprop etc.
[0.524046, 0.488576, 0.514498, 0.511442, 0.526407, 0.513901, 0.481409, 0.466486, ]
```

wang untrained MRR 0.768242

1x above (inp_e_dropout=0 dropout=0 cdim=1/2 ptscorer=B.dot_ptscorer sdim=1/2 "opt='rmsprop'") on wang (attn1511-4033621cc636bab1) - 0.822308

1x above + epoch_fract=1/8 (attn1511-3389ef1cd1a79ca4) - 0.842308

1x above (w/ epoch_fract=1/8 ),  (attn1511--82ea9b99d6401ac) - 0.834872

1x above (w/ epoch_fract=1/8 ),  (attn1511--204bfdeed994d170, attn1511--204bfdeed994d170) - 0.833077, 0.851795

1x above (w/ epoch_fract=1/8 ),  (attn1511-39d39c15dc15bda2) - 0.835641

1x above (w/ epoch_fract=1/8 ), adam (attn1511--309a8fcfd0b885cb) - 0.872308

8x uaw10649016a51d0_rmsprop - 0.855185 (95% [0.846702, 0.863668]):

```
10785296.arien.ics.muni.cz.uaw10649016a51d0_rmsprop etc.
[0.857326, 0.857326, 0.842821, 0.870256, 0.854487, 0.867051, 0.854121, 0.838095, ]
```

### cdim=1

A different base model ``10649015.arien.ics.muni.cz.a51d0_sCdot`` (attn1511--156abb54ad7724db) is wider with inp_e_dropout=0 dropout=0 ptscorer=B.dot_ptscorer sdim=1/2 cdim=1:

	{"Ddim": "2", "adim": "0.5", "attn_mode": "sum", "batch_size": "192", "cdim": "1", "cfiltlen": "3", "cnnact": "tanh", "cnninit": "glorot_uniform", "dropout": "0", "e_add_flags": "True", "embdim": "300", "focus_act": "softmax", "inp_e_dropout": "0", "l2reg": "0.0001", "loss": "binary_crossentropy", "mlpsum": "sum", "pool_layer": "<class 'keras.layers.convolutional.MaxPooling1D'>", "project": "True", "ptscorer": "<function dot_ptscorer at 0xcba4050>", "rnn": "<class 'keras.layers.recurrent.GRU'>", "rnnact": "tanh", "rnnbidi": "True", "rnnbidi_mode": "sum", "rnninit": "glorot_uniform", "rnnlevels": "1", "sdim": "0.5"}

Baseline (without pretraining) - TODO (not wip)

4x Retrained, no dropout uay1078460_2a51d0_s12c1 - 0.479510 (95% [0.444088, 0.514932]):

```
10792075.arien.ics.muni.cz.uay1078460_2a51d0_s12c1 etc.
[0.490090, 0.482423, 0.443009, 0.502519, ]
```

4x ``"fix_layers=['emb', 'rnnf', 'rnnb']"`` uay1078460_2a51d0_s12c1_Fembrnn - 0.461159 (95% [0.407030, 0.515288]):

```
10792077.arien.ics.muni.cz.uay1078460_2a51d0_s12c1_Fembrnn etc.
[0.469608, 0.469617, 0.499304, 0.406107, ]
```

above + rmsprop - 0.503849

### cdim=3, MLP

A yet another base model that should be closer to good performance on ay - ``10791244.arien.ics.muni.cz.u2a51d0_s12c3a1D1`` (attn1511--6d309aea043d0d0a):

	{"Ddim": "1", "adim": "1", "attn_mode": "sum", "batch_size": "192", "cdim": "3", "cfiltlen": "3", "cnnact": "tanh", "cnninit": "glorot_uniform", "dropout": "0", "dropoutfix_inp": "0", "dropoutfix_rec": "0", "e_add_flags": "True", "embdim": "300", "epoch_fract": "0.25", "focus_act": "softmax", "inp_e_dropout": "0", "inp_w_dropout": "0", "l2reg": "0.0001", "loss": "binary_crossentropy", "mlpsum": "sum", "nb_epoch": "16", "pool_layer": "<class 'keras.layers.convolutional.MaxPooling1D'>", "project": "True", "ptscorer": "<function mlp_ptscorer at 0x8e6c488>", "rnn": "<class 'keras.layers.recurrent.GRU'>", "rnnact": "tanh", "rnnbidi": "True", "rnnbidi_mode": "sum", "rnninit": "glorot_uniform", "rnnlevels": "1", "sdim": "0.5"}

4x baseline (whtout pretraining) ay_2a51d0_s12c3a1D1 - 0.473913 (95% [0.446784, 0.501043]):

```
10792018.arien.ics.muni.cz.ay_2a51d0_s12c3a1D1 etc.
[0.502280, 0.472003, 0.462177, 0.459193, ]
```

4x retrained uay10791244_2a51d0_s12c3a1D1 - 0.453239 (95% [0.424928, 0.481551]):

```
10811029.arien.ics.muni.cz.uay10791244_2a51d0_s12c3a1D1 etc.
[0.477960, 0.427921, 0.450896, 0.456180, ]
```

Ubuntu Dialog RNN on Para
-------------------------

Baseline: TODO

Transfer:

	$ python tools/ubuntu_para_transfer.py rnn ubu-weights-rnn--23fa2eff7cda310d-bestval.h5 data/anssel/ubuntu/v2-vocab.pickle data/para/msr/msr-para-train.tsv data/para/msr/msr-para-val.tsv pdim=1 "pact='tanh'" ptscorer=B.dot_ptscorer inp_e_dropout=0 dropout=0  "loss='binary_crossentropy'"
	RunID: rnn-1ccc561a2702b636  ({"Ddim": "2", "balance_class": "True", "batch_size": "64", "dropout": "0", "dropoutfix_inp": "0", "dropoutfix_rec": "0", "e_add_flags": "True", "embdim": "300", "epoch_fract": "0.25", "fix_layers": "[]", "inp_e_dropout": "0", "inp_w_dropout": "0", "l2reg": "0.0001", "loss": "binary_crossentropy", "mlpsum": "sum", "nb_epoch": "16", "opt": "adam", "pact": "tanh", "pdim": "1", "project": "True", "ptscorer": "<function dot_ptscorer at 0xb296050>", "rnn": "<class 'keras.layers.recurrent.GRU'>", "rnnact": "tanh", "rnnbidi": "True", "rnnbidi_mode": "sum", "rnninit": "glorot_uniform", "rnnlevels": "1", "sdim": "2"})

para Val (bef. train) Accuracy: raw 0.692000 (y=0 0.000000, y=1 1.000000), bal 0.500000;  F-Score: 0.817967

para Val Accuracy: raw 0.726000 (y=0 0.337662, y=1 0.898844), bal 0.618253;  F-Score: 0.819499

"fix_layers=['emb', 'rnnf', 'rnnb']" para Val Accuracy: raw 0.718000 (y=0 0.415584, y=1 0.852601), bal 0.634093;  F-Score: 0.807114

Ubuntu Dialog RNN on STS
------------------------

Baseline: TODO

Transfer:

	$ python tools/ubuntu_sts_transfer.py rnn ubu-weights-rnn--23fa2eff7cda310d-bestval.h5 data/anssel/ubuntu/v2-vocab.pickle data/sts/semeval-sts/all/201[-4].[^t]* -- data/sts/semeval-sts/all/2014.tweet-news.test.tsv -- pdim=1 "pact='tanh'" ptscorer=B.dot_ptscorer inp_e_dropout=0 dropout=0
	RunID: rnn-7ccbf7865c8be68c  ({"Ddim": "2", "batch_size": "64", "dropout": "0", "dropoutfix_inp": "0", "dropoutfix_rec": "0", "e_add_flags": "True", "embdim": "300", "fix_layers": "[]", "inp_e_dropout": "0", "inp_w_dropout": "0", "l2reg": "0.0001", "loss": "categorical_crossentropy", "mlpsum": "sum", "nb_epoch": "16", "opt": "adam", "pact": "tanh", "pdim": "1", "project": "True", "ptscorer": "<function dot_ptscorer at 0x8db7b90>", "rnn": "<class 'keras.layers.recurrent.GRU'>", "rnnact": "tanh", "rnnbidi": "True", "rnnbidi_mode": "sum", "rnninit": "glorot_uniform", "rnnlevels": "1", "sdim": "2"})

sts Val (bef. train) Pearson: -0.640768

Uh, it's weird... TODO!
