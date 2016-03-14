Answer Sentence Selection Avg Parameters
========================================

Avg is the super-baseline primitive model.  We don't fit into this model
terribly well because it is usually combined with #overlaps features; we
have these features not in the output layer, but as boolean flags in the
input layer, which works great for sequence models, but tends not to carry
well here.

A generalization of this model are the
[Deep Averaging Networks](http://cs.umd.edu/~miyyer/pubs/2015_acl_dan.pdf).

## wang

Basic configuration:

	{"Ddim": "1", "balance_class": "False", "batch_size": "160", "deep": "0", "e_add_flags": "True", "embdim": "300", "epoch_fract": "0.25", "inp_e_dropout": "0.3333333333333333", "inp_w_dropout": "0", "l2reg": "1e-05", "loss": "<function ranknet at 0x7fc9bedab1e0>", "mlpsum": "sum", "nb_epoch": "16", "nnact": "relu", "nninit": "glorot_uniform", "pact": "tanh", "pdim": "1", "project": "True", "ptscorer": "<function dot_ptscorer at 0x7fc9bee25c80>"}

Baseline - val MRR [0.738617, 0.757253, 0.761796].  The model has high capacity,
train MRR [0.894115, 0.883907].

No dropout - val MRR [0.758046, 0.752949].

inp w dropout 1/3, inp e dropout 0 - val MRR [0.685435, 0.637266, 0.686166]
(train MRR ~0.78).

w=1/3, e=0, deep=2, nnrelu, ptan (the DAN setup) - val MRR [0.700993, 0.683716].

TODO: prelu

TODO: nntan

TODO: preprojection
