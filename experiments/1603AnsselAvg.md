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

Baseline (dot) - val MRR [0.738617, 0.757253, 0.761796].  The model has high capacity,
train MRR [0.894115, 0.883907].

No dropout (dot) - val MRR [0.758046, 0.752949].

MLP - val MRR [0.783238, 0.801978, 0.815309]

prelu, MLP - val MRR [0.763924, 0.800371, 0.769908]

inp w dropout 1/3, inp e dropout 0, dot - val MRR [0.685435, 0.637266, 0.686166]
(train MRR ~0.78).

inp w dropout 1/3, inp e dropout 0, MLP - val MRR [0.811568, 0.816171, 0.787179]

inp w dropout 1/3, inp e dropout 0, prelu, MLP - val MRR [0.808087, 0.800500, 0.786611]

wdrop=1/3, edrop=0, deep=2, nnrelu, ptan (the DAN setup), dot - val MRR [0.700993, 0.683716].

wdrop=1/3, edrop=0, deep=2, nnrelu, prelu, dot - val MRR [0.577521, 0.550104, 0.572985].
relu+dot-product is apparently broken.

wdrop=1/3, edrop=0, deep=2, nnrelu, prelu, MLP - val MRR [0.836593, 0.825581, 0.837040].
Interestingly, train MRR very similar rather than higher!  But overfits in later epochs as usual.

wdrop=1/3, edrop=0, deep=2, nntan, ptan, dot - val MRR [0.721977, 0.762339, 0.733813].

preprojection, dot - val MRR [0.746822, 0.715433, 0.736194]

preprojection, wact=tanh, dot - val MRR [0.752625, 0.731026, 0.732255]

Summary:
  * avg - MLP scorer
  * DAN - wdrop=1/3, edrop=0, deep=2, nnrelu, prelu, MLP
