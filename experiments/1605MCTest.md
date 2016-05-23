1605 MCTest Experiments
=======================

Master Table
------------

  * R_rm_2avgBV_EP100_L1e-5_mask
  * R_rm_2danBV_EP100_L1e-5_mask_W13
  * R_rm_2rnnBV_EP100_L1e-4_mask_i13d13 (16)
  * R_rm_2cnnBV_EP100_L1e-4_mask_i13d13 (16)
  * R_rm_2rnncnnBV_EP100_L1e-4_mask_i13d13 (8)
  * R_rm_2a51BV_EP100_L1e-5_mask_fasgmn_crelu (16)
  * R_urm_11299592rnnBV_EP100_mask_rmsprop_mlp


Note that some of the no-relevance measurements below are out of date (wrongly
evaluated) and that we need to retrain everything with fixed dataset loading
routines anyway.  In other words, all the results here are *a little* out of date,
while some no-relevance ones are *very* out of date.

### 160 all

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.576985 | 0.618229 | 0.764453 | 0.556250 | 0.725000  | (defaults)
|                          |±0.008616 |±0.018391 |±0.011629 |±0.011982 |±0.008204  |
| DAN                      | 0.590034 | 0.628125 | 0.769965 | 0.576823 | 0.741298  | ``inp_e_dropout=0`` ``inp_w_dropout=1/3`` ``deep=2`` ``pact='relu'``
|                          |±0.008681 |±0.014717 |±0.007376 |±0.010082 |±0.006551  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| RNN                      | 0.608488 | 0.551042 | 0.728038 | 0.533333 | 0.719444  | ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.029666 |±0.011416 |±0.007944 |±0.019546 |±0.011545  |
| CNN                      | 0.658066 | 0.560417 | 0.733811 | 0.578385 | 0.745616  | ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.021499 |±0.019324 |±0.012702 |±0.013669 |±0.008400  |
| RNN-CNN                  | 0.597128 | 0.584375 | 0.745486 | 0.551042 | 0.725651  | ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.038743 |±0.027304 |±0.015462 |±0.019763 |±0.015108  |
| attn1511                 | 0.686613 | 0.537500 | 0.719227 | 0.544010 | 0.721050  | ``focus_act='sigmoid/maxnorm'`` ``cnnact='relu'``
|                          |±0.061481 |±0.028172 |±0.018213 |±0.032517 |±0.020648  |
| Ubu. RNN w/ MLP          | 0.678243 | 0.592222 | 0.750370 | 0.611944 | 0.759630  | ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'``
|                          |±0.035476 |±0.020943 |±0.013777 |±0.022575 |±0.014356  |

no-relevance variants

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.458514 | 0.505000 | 0.669642 | 0.368333 | 0.569120  | ``rel_mode=None``
|                          |±0.014709 |±0.037660 |±0.025168 |±0.018931 |±0.011701  |
| avg                      | 0.549747 | 0.560417 | 0.738628 | 0.561979 | 0.734896  | ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``f_add_S1=['bm25']`` ``rel_mode=None``
|                          |±0.012311 |±0.015481 |±0.007239 |±0.027891 |±0.019026  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| cnn                      | 0.486824 | 0.333333 | 0.532292 | 0.302083 | 0.524798  | ``inp_e_dropout=1/3`` ``dropout=1/3`` ``rel_mode=None``
|                          |±0.141443 |±0.041801 |±0.035924 |±0.055925 |±0.042405  |
| cnn                      | 0.476014 | 0.387500 | 0.594579 | 0.381250 | 0.585808  | ``inp_e_dropout=1/3`` ``dropout=1/3`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode=None`` ``f_add_S1=['bm25']``
|                          |±0.031358 |±0.023881 |±0.030520 |±0.038436 |±0.023545  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| Ubu. RNN w/ MLP          | 0.551689 | 0.483333 | 0.652917 | 0.391667 | 0.591314  | ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'`` ``rel_mode=None``
|                          |±0.087681 |±0.050239 |±0.032152 |±0.063852 |±0.049654  |
| Ubu. RNN w/ MLP          | 0.578716 | 0.437500 | 0.623097 | 0.391667 | 0.603817  | ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode=None`` ``f_add_S1=['bm25']``
|                          |±0.078349 |±0.064514 |±0.041539 |±0.057450 |±0.032571  |


### 160 one

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.632732 | 0.744104 | 0.847976 | 0.653460 | 0.789156  | ``mcqtypes=['one']``
|                          |±0.012922 |±0.026593 |±0.017121 |±0.027497 |±0.015760  |
| DAN                      | 0.650221 | 0.771226 | 0.872642 | 0.680804 | 0.811477  | ``mcqtypes=['one']`` ``inp_e_dropout=0`` ``inp_w_dropout=1/3`` ``deep=2`` ``pact='relu'``
|                          |±0.014159 |±0.025104 |±0.014396 |±0.016779 |±0.010076  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| RNN                      | 0.643409 | 0.649764 | 0.795204 | 0.583147 | 0.755348  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.029702 |±0.023028 |±0.013176 |±0.033079 |±0.019035  |
| CNN                      | 0.706646 | 0.708726 | 0.829599 | 0.655134 | 0.794968  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.023560 |±0.021613 |±0.013824 |±0.020176 |±0.012053  |
| RNN-CNN                  | 0.643778 | 0.731132 | 0.840212 | 0.617188 | 0.771670  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.047369 |±0.020491 |±0.013404 |±0.040959 |±0.026156  |
| attn1511                 | 0.724411 | 0.641509 | 0.793042 | 0.611049 | 0.764602  | ``mcqtypes=['one']`` ``focus_act='sigmoid/maxnorm'`` ``cnnact='relu'``
|                          |±0.061083 |±0.053909 |±0.031519 |±0.051954 |±0.033187  |
| Ubu. RNN w/ MLP          | 0.749239 | 0.701887 | 0.825052 | 0.736310 | 0.841071  | ``mcqtypes=['one']`` ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'``
|                          |±0.024649 |±0.031043 |±0.017206 |±0.033285 |±0.020334  |

no-relevance variants

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.378011 | 0.437931 | 0.608888 | 0.368966 | 0.589642  | ``mcqtypes=['one']`` ``rel_mode=None``
|                          |±0.024726 |±0.037537 |±0.023100 |±0.030343 |±0.018065  |
| avg                      | 0.412640 | 0.459052 | 0.627830 | 0.390086 | 0.589658  | ``mcqtypes=['one']`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode='bm25'``
|                          |±0.072462 |±0.081586 |±0.060286 |±0.091520 |±0.068998  |
| avg                      | 0.474090 | 0.517241 | 0.670833 | 0.484914 | 0.658578  | ``mcqtypes=['one']`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``f_add_S2=['bm25']``
|                          |±0.119700 |±0.177710 |±0.132890 |±0.147954 |±0.113760  |
| avg                      | 0.428221 | 0.547414 | 0.705024 | 0.422414 | 0.620692  | ``mcqtypes=['one']`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``f_add_S1=['bm25']`` ``rel_mode=None``
|                          |±0.016823 |±0.039310 |±0.022457 |±0.035307 |±0.023751  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| cnn                      | 0.341036 | 0.340517 | 0.540594 | 0.258621 | 0.492174  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode='bm25'``
|                          |±0.071499 |±0.072699 |±0.058777 |±0.065660 |±0.046521  |
| cnn                      | 0.445028 | 0.439655 | 0.635165 | 0.428879 | 0.620451  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode=None`` ``f_add_S1=['bm25']``
|                          |±0.013424 |±0.049409 |±0.049101 |±0.053661 |±0.038254  |

### 160 multiple

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.529728 | 0.518657 | 0.698383 | 0.471191 | 0.668864  | ``mcqtypes=['multiple']``
|                          |±0.010205 |±0.022407 |±0.012595 |±0.019731 |±0.014296  |
| DAN                      | 0.539014 | 0.514925 | 0.688744 | 0.485840 | 0.679891  | ``mcqtypes=['multiple']`` ``inp_e_dropout=0`` ``inp_w_dropout=1/3`` ``deep=2`` ``pact='relu'``
|                          |±0.007369 |±0.011594 |±0.005723 |±0.010220 |±0.007904  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| RNN                      | 0.578886 | 0.472948 | 0.674907 | 0.489746 | 0.688029  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.031184 |±0.018592 |±0.012321 |±0.017889 |±0.010241  |
| cnn                      | 0.616885 | 0.443097 | 0.658038 | 0.511230 | 0.702433  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.021803 |±0.030378 |±0.019382 |±0.012134 |±0.007949  |
| rnncnn                   | 0.557584 | 0.468284 | 0.670553 | 0.493164 | 0.685384  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.033727 |±0.034702 |±0.019533 |±0.021274 |±0.014198  |
| attn1511                 | 0.654572 | 0.455224 | 0.660836 | 0.485352 | 0.682943  | ``mcqtypes=['multiple']`` ``focus_act='sigmoid/maxnorm'`` ``cnnact='relu'``
|                          |±0.064150 |±0.024352 |±0.015673 |±0.025059 |±0.016047  |
| rnn                      | 0.618061 | 0.505473 | 0.691294 | 0.503125 | 0.688368  | ``mcqtypes=['multiple']`` ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'``
|                          |±0.045654 |±0.035694 |±0.022683 |±0.016402 |±0.010690  |


no-relevance variants

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.405567 | 0.400000 | 0.581462 | 0.400000 | 0.582550  | ``mcqtypes=['multiple']`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode='bm25'``
|                          |±0.035409 |±0.086334 |±0.061709 |±0.021754 |±0.019396  |
| avg                      | 0.399249 | 0.404167 | 0.610759 | 0.356250 | 0.562532  | ``mcqtypes=['multiple']`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``f_add_S2=['bm25']``
|                          |±0.044402 |±0.084109 |±0.067733 |±0.015481 |±0.011106  |
| avg                      | 0.434768 | 0.337500 | 0.578676 | 0.395833 | 0.604846  | ``mcqtypes=['multiple']`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``f_add_S1=['bm25']`` ``rel_mode=None``
|                          |±0.014055 |±0.045016 |±0.028711 |±0.027649 |±0.014179  |
| avg                      | 0.370355 | 0.411667 | 0.599526 | 0.389167 | 0.582390  | ``mcqtypes=['multiple']`` ``rel_mode=None``
|                          |±0.012886 |±0.037335 |±0.026088 |±0.012401 |±0.008294  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| cnn                      | 0.350410 | 0.295833 | 0.508122 | 0.395833 | 0.586610  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode='bm25'``
|                          |±0.064220 |±0.116108 |±0.083493 |±0.060234 |±0.045301  |
| cnn                      | 0.435792 | 0.320833 | 0.559598 | 0.379167 | 0.590047  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode=None`` ``f_add_S1=['bm25']``
|                          |±0.010468 |±0.033952 |±0.031779 |±0.022842 |±0.015296  |

### 500 all

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.576985 | 0.556563 | 0.727448 | 0.542500 | 0.719635  | (defaults)
|                          |±0.008616 |±0.011603 |±0.007554 |±0.010536 |±0.006081  |
| DAN                      | 0.590034 | 0.542813 | 0.718958 | 0.559583 | 0.728273  | ``inp_e_dropout=0`` ``inp_w_dropout=1/3`` ``deep=2`` ``pact='relu'``
|                          |±0.008681 |±0.008632 |±0.004980 |±0.007347 |±0.004740  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| rnn                      | 0.608488 | 0.500625 | 0.689818 | 0.493750 | 0.686988  | ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.029666 |±0.014831 |±0.008939 |±0.012292 |±0.008004  |
| cnn                      | 0.658066 | 0.528750 | 0.711172 | 0.522500 | 0.708437  | ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.021499 |±0.013272 |±0.008906 |±0.008752 |±0.005107  |
| rnncnn                   | 0.597128 | 0.511875 | 0.697760 | 0.508125 | 0.695729  | ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.038743 |±0.019034 |±0.013000 |±0.014454 |±0.009477  |
| attn1511                 | 0.686613 | 0.485000 | 0.683255 | 0.506875 | 0.698012  | ``focus_act='sigmoid/maxnorm'`` ``cnnact='relu'``
|                          |±0.061481 |±0.026726 |±0.015612 |±0.020704 |±0.013460  |
| rnn                      | 0.678243 | 0.570333 | 0.726528 | 0.538000 | 0.717074  | ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'``
|                          |±0.035476 |±0.011504 |±0.008024 |±0.015005 |±0.010569  |

no-relevance variants

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.485743 | 0.471000 | 0.668667 | 0.423000 | 0.643403  | ``rel_mode=None``
|                          |±0.018741 |±0.015864 |±0.010487 |±0.014483 |±0.010295  |
| avg                      | 0.549747 | 0.518750 | 0.704531 | 0.506250 | 0.699028  | ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``f_add_S1=['bm25']`` ``rel_mode=None``
|                          |±0.012311 |±0.011400 |±0.006789 |±0.011941 |±0.008802  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| cnn                      | 0.465963 | 0.380625 | 0.610521 | 0.373125 | 0.608177  | ``inp_e_dropout=1/3`` ``dropout=1/3`` ``rel_mode=None``
|                          |±0.104367 |±0.052186 |±0.036275 |±0.036130 |±0.026713  |
| cnn                      | 0.550760 | 0.510625 | 0.699531 | 0.508958 | 0.700868  | ``inp_e_dropout=1/3`` ``dropout=1/3`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode=None`` ``f_add_S1=['bm25']``
|                          |±0.010368 |±0.015977 |±0.010053 |±0.026774 |±0.019235  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| rnn                      | 0.595861 | 0.491875 | 0.674219 | 0.506601 | 0.703681  | ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'`` ``rel_mode=None``
|                          |±0.033640 |±0.026679 |±0.017617 |±0.013612 |±0.020828  |
| rnn                      | 0.607939 | 0.491875 | 0.676042 | 0.508958 | 0.698889  | ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode=None`` ``f_add_S1=['bm25']``
|                          |±0.029949 |±0.027246 |±0.015917 |±0.012409 |±0.009226  |


### 500 one

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.632732 | 0.611192 | 0.768290 | 0.587086 | 0.748851  | ``mcqtypes=['one']``
|                          |±0.012922 |±0.017245 |±0.009873 |±0.018124 |±0.010366  |
| DAN                      | 0.650221 | 0.603924 | 0.761446 | 0.636259 | 0.776597  | ``mcqtypes=['one']`` ``inp_e_dropout=0`` ``inp_w_dropout=1/3`` ``deep=2`` ``pact='relu'``
|                          |±0.014159 |±0.016462 |±0.008623 |±0.012985 |±0.007635  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| rnn                      | 0.643409 | 0.545058 | 0.722626 | 0.539062 | 0.716912  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.029702 |±0.021225 |±0.011171 |±0.016418 |±0.010984  |
| cnn                      | 0.706646 | 0.587936 | 0.752483 | 0.570542 | 0.738990  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.023560 |±0.021122 |±0.013158 |±0.012510 |±0.006880  |
| rnncnn                   | 0.643778 | 0.575581 | 0.742127 | 0.553768 | 0.725107  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.047369 |±0.031873 |±0.020092 |±0.023455 |±0.015103  |
| attn1511                 | 0.724411 | 0.523256 | 0.710938 | 0.571232 | 0.737956  | ``mcqtypes=['one']`` ``focus_act='sigmoid/maxnorm'`` ``cnnact='relu'``
|                          |±0.061083 |±0.035323 |±0.021406 |±0.035533 |±0.023051  |
| rnn                      | 0.749239 | 0.617054 | 0.768928 | 0.641422 | 0.783211  | ``mcqtypes=['one']`` ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'``
|                          |±0.024649 |±0.024375 |±0.016828 |±0.016967 |±0.010961  |

no-relevance variants

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.412640 | 0.399235 | 0.630530 | 0.354592 | 0.576958  | ``mcqtypes=['one']`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode='bm25'``
|                          |±0.072462 |±0.067582 |±0.051911 |±0.059147 |±0.047605  |
| avg                      | 0.474090 | 0.456633 | 0.676478 | 0.408163 | 0.615624  | ``mcqtypes=['one']`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``f_add_S2=['bm25']``
|                          |±0.119700 |±0.081351 |±0.059573 |±0.110791 |±0.086296  |
| avg                      | 0.428221 | 0.397959 | 0.632828 | 0.371599 | 0.582809  | ``mcqtypes=['one']`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``f_add_S1=['bm25']`` ``rel_mode=None``
|                          |±0.016823 |±0.020896 |±0.018232 |±0.014482 |±0.010257  |
| avg                      | 0.378011 | 0.377551 | 0.613206 | 0.283333 | 0.528080  | ``mcqtypes=['one']`` ``rel_mode=None``
|                          |±0.024726 |±0.017996 |±0.012637 |±0.010620 |±0.008714  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| cnn                      | 0.341036 | 0.313776 | 0.565923 | 0.220238 | 0.468830  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode='bm25'``
|                          |±0.071499 |±0.048210 |±0.040105 |±0.051022 |±0.044523  |
| cnn                      | 0.445028 | 0.377551 | 0.621069 | 0.369898 | 0.581584  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode=None`` ``f_add_S1=['bm25']``
|                          |±0.013424 |±0.051891 |±0.038740 |±0.023950 |±0.019171  |

### 500 multiple

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.529728 | 0.515351 | 0.696637 | 0.505526 | 0.695408  | ``mcqtypes=['multiple']``
|                          |±0.010205 |±0.015808 |±0.011206 |±0.010165 |±0.006319  |
| DAN                      | 0.539014 | 0.496711 | 0.686906 | 0.495998 | 0.688199  | ``mcqtypes=['multiple']`` ``inp_e_dropout=0`` ``inp_w_dropout=1/3`` ``deep=2`` ``pact='relu'``
|                          |±0.007369 |±0.011787 |±0.007208 |±0.007236 |±0.005021  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| rnn                      | 0.578886 | 0.467105 | 0.665068 | 0.456174 | 0.662173  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.031184 |±0.019237 |±0.011411 |±0.013046 |±0.007820  |
| cnn                      | 0.616885 | 0.484101 | 0.680007 | 0.482660 | 0.683101  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.021803 |±0.018044 |±0.010786 |±0.011948 |±0.007248  |
| rnncnn                   | 0.557584 | 0.463816 | 0.664291 | 0.470274 | 0.671367  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.033727 |±0.015745 |±0.011134 |±0.016007 |±0.010931  |
| attn1511                 | 0.654572 | 0.456140 | 0.662372 | 0.453506 | 0.664888  | ``mcqtypes=['multiple']`` ``focus_act='sigmoid/maxnorm'`` ``cnnact='relu'``
|                          |±0.064150 |±0.027405 |±0.015576 |±0.010830 |±0.006845  |
| rnn                      | 0.618061 | 0.535088 | 0.694542 | 0.452236 | 0.662229  | ``mcqtypes=['multiple']`` ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'``
|                          |±0.045654 |±0.011077 |±0.006828 |±0.016914 |±0.012455  |

no-relevance variants

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.405567 | 0.330000 | 0.534753 | 0.355574 | 0.556905  | ``mcqtypes=['multiple']`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode='bm25'``
|                          |±0.035409 |±0.053552 |±0.040338 |±0.032897 |±0.027185  |
| avg                      | 0.399249 | 0.387500 | 0.574239 | 0.398649 | 0.585446  | ``mcqtypes=['multiple']`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``f_add_S2=['bm25']``
|                          |±0.044402 |±0.079724 |±0.053323 |±0.060379 |±0.044064  |
| avg                      | 0.434768 | 0.332500 | 0.545009 | 0.391047 | 0.593727  | ``mcqtypes=['multiple']`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``f_add_S1=['bm25']`` ``rel_mode=None``
|                          |±0.014055 |±0.027649 |±0.016885 |±0.025173 |±0.017380  |
| avg                      | 0.370355 | 0.337000 | 0.533360 | 0.313176 | 0.524543  | ``mcqtypes=['multiple']`` ``rel_mode=None``
|                          |±0.012886 |±0.017580 |±0.011121 |±0.012136 |±0.008670  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| cnn                      | 0.350410 | 0.345000 | 0.546280 | 0.280405 | 0.499131  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode='bm25'``
|                          |±0.064220 |±0.052709 |±0.036524 |±0.039743 |±0.029830  |
| cnn                      | 0.435792 | 0.365000 | 0.553920 | 0.383446 | 0.590936  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode=None`` ``f_add_S1=['bm25']``
|                          |±0.010468 |±0.049987 |±0.033852 |±0.016650 |±0.012290  |

Baselines
---------

rm1 (mc160) BV_EP100_L1e-4_mask:

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.473810 | 0.450000 | 0.599317 | 0.341667 | 0.539138  | (defaults)
|                          |±0.167931 |±0.091999 |±0.074355 |±0.074034 |±0.058038  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| rnn                      | 0.888095 | 0.516667 | 0.669134 | 0.380556 | 0.573030  | (defaults)
|                          |±0.117224 |±0.044017 |±0.047076 |±0.060096 |±0.037937  |
| cnn                      | 0.909524 | 0.461111 | 0.623281 | 0.297222 | 0.515611  | (defaults)
|                          |±0.154028 |±0.113202 |±0.094241 |±0.082914 |±0.070081  |
| rnncnn                   | 0.861905 | 0.372222 | 0.556731 | 0.261111 | 0.477589  | (defaults)
|                          |±0.199392 |±0.071167 |±0.060497 |±0.061976 |±0.051649  |
| attn1511                 | 0.690476 | 0.405556 | 0.572132 | 0.286111 | 0.499144  | (defaults)
|                          |±0.301293 |±0.097732 |±0.072291 |±0.077839 |±0.053568  |

rm5 (mc500) BV_EP100_L1e-4_mask:

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.475000 | 0.556667 | 0.700880 | 0.425556 | 0.607853  | (defaults)
|                          |±0.096706 |±0.110676 |±0.075876 |±0.092588 |±0.066727  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| rnn                      | 0.749444 | 0.553333 | 0.697184 | 0.468889 | 0.641769  | (defaults)
|                          |±0.122174 |±0.069259 |±0.036753 |±0.031201 |±0.020402  |
| cnn                      | 0.828000 | 0.404000 | 0.583433 | 0.285333 | 0.500116  | (defaults)
|                          |±0.256912 |±0.126040 |±0.085004 |±0.051668 |±0.049098  |
| rnncnn                   | 0.681111 | 0.380000 | 0.552492 | 0.340000 | 0.539139  | (defaults)
|                          |±0.562313 |±0.371792 |±0.291447 |±0.190750 |±0.151157  |
| attn1511                 | 0.895000 | 0.555000 | 0.693143 | 0.438333 | 0.632456  | (defaults)
|                          |±0.180124 |±0.072484 |±0.049883 |±0.048829 |±0.034950  |

More complete rm5 measurements:

16x R_rm5_2avgBV_EP100_mask_L1e-5 - 0.632500 (95% [0.622620, 0.642380]):

```
11299522.arien.ics.muni.cz.R_rm5_2avgBV_EP100_mask_L1e-5 etc.
[0.620000, 0.600000, 0.640000, 0.660000, 0.640000, 0.620000, 0.600000, 0.620000, 0.640000, 0.620000, 0.660000, 0.640000, 0.640000, 0.620000, 0.660000, 0.640000, ]
```

16x R_rm5_2danBV_EP100_mask_L1e-5 - 0.613750 (95% [0.576124, 0.651376]):

```
11299524.arien.ics.muni.cz.R_rm5_2danBV_EP100_mask_L1e-5 etc.
[0.660000, 0.660000, 0.640000, 0.640000, 0.620000, 0.600000, 0.660000, 0.420000, 0.600000, 0.700000, 0.620000, 0.460000, 0.620000, 0.620000, 0.660000, 0.640000, ]
```

9x R_rm5_2rnnBV_EP100_L1e-4_mask - 0.551111 (95% [0.521133, 0.581089]):

```
11290472.arien.ics.muni.cz.R_rm5_2rnnBV_EP100_L1e-4_mask etc.
[0.540000, 0.600000, 0.600000, 0.560000, 0.540000, 0.600000, 0.500000, 0.520000, 0.500000, ]
```

8x R_rm5_2cnnBV_EP100_L1e-4_mask - 0.472500 (95% [0.362558, 0.582442]):

```
11290473.arien.ics.muni.cz.R_rm5_2cnnBV_EP100_L1e-4_mask etc.
[0.360000, 0.600000, 0.400000, 0.580000, 0.620000, 0.600000, 0.340000, 0.280000, ]
```

6x R_rm5_2rnncnnBV_EP100_L1e-4_mask - 0.440000 (95% [0.308367, 0.571633]):

```
11290474.arien.ics.muni.cz.R_rm5_2rnncnnBV_EP100_L1e-4_mask etc.
[0.580000, 0.340000, 0.300000, 0.380000, 0.640000, 0.400000, ]
```

3x R_rm5_2a51BV_EP100_L1e-4_mask - 0.540000 (95% [0.432673, 0.647327]):

```
11290475.arien.ics.muni.cz.R_rm5_2a51BV_EP100_L1e-4_mask etc.
[0.560000, 0.580000, 0.480000, ]
```


Joint dataset rm (mc660):

16x R_rm_2avgBV_EP100_L1e-5_mask - 0.592969 (95% [0.583858, 0.602080]):

```
11304888.arien.ics.muni.cz.R_rm_2avgBV_EP100_L1e-5_mask etc.
[0.600000, 0.600000, 0.612500, 0.587500, 0.587500, 0.600000, 0.575000, 0.587500, 0.600000, 0.625000, 0.562500, 0.600000, 0.612500, 0.575000, 0.600000, 0.562500, ]
```

16x R_rm_2danBV_EP100_L1e-5_mask_W13 - 0.598437 (95% [0.586229, 0.610646]):

```
11304890.arien.ics.muni.cz.R_rm_2danBV_EP100_L1e-5_mask_W13 etc.
[0.575000, 0.625000, 0.625000, 0.612500, 0.612500, 0.625000, 0.600000, 0.575000, 0.587500, 0.550000, 0.612500, 0.600000, 0.600000, 0.625000, 0.562500, 0.587500, ]
```

6x R_rm_2rnnBV_EP100_L1e-4_mask - 0.531250 (95% [0.486604, 0.575896]):

```
11290454.arien.ics.muni.cz.R_rm_2rnnBV_EP100_L1e-4_mask etc.
[0.575000, 0.450000, 0.562500, 0.562500, 0.525000, 0.512500, ]
```

3x R_rm_2cnnBV_EP100_L1e-4_mask - 0.512500 (95% [0.205104, 0.819896]):

```
11290455.arien.ics.muni.cz.R_rm_2cnnBV_EP100_L1e-4_mask etc.
[0.600000, 0.337500, 0.600000, ]
```

1x R_rm_2rnncnnBV_EP100_L1e-4_mask - 0.337500 (95% [nan, nan]):

```
11290456.arien.ics.muni.cz.R_rm_2rnncnnBV_EP100_L1e-4_mask etc.
[0.337500, ]
```

3x R_rm_2a51BV_EP100_L1e-4_mask - 0.495833 (95% [0.457105, 0.534562]):

```
11290457.arien.ics.muni.cz.R_rm_2a51BV_EP100_L1e-4_mask etc.
[0.512500, 0.500000, 0.475000, ]
```

3x R_urm_11299592rnnBV_EP100_mask_rmsprop_mlp - 0.562500 (95% [0.511793, 0.613207]):

```
11305164.arien.ics.muni.cz.R_urm_11299592rnnBV_EP100_mask_rmsprop_mlp etc.
[0.562500, 0.587500, 0.537500, ]
```


### Only one-sentence questions

6x R_rm_2avgBV_EP100_L1e-4_mask_one - 0.393163 (95% [0.246874, 0.539451]):

```
11290483.arien.ics.muni.cz.R_rm_2avgBV_EP100_L1e-4_mask_one etc.
[0.346154, 0.269231, 0.564103, 0.333333, 0.602564, 0.243590, ]
```

6x R_rm_2danBV_EP100_L1e-4_mask_one - 0.480769 (95% [0.364836, 0.596703]):

```
11290484.arien.ics.muni.cz.R_rm_2danBV_EP100_L1e-4_mask_one etc.
[0.525641, 0.320513, 0.551282, 0.564103, 0.333333, 0.589744, ]
```

3x R_rm_2rnnBV_EP100_L1e-4_mask_one - 0.538462 (95% [0.493421, 0.583502]):

```
11290485.arien.ics.muni.cz.R_rm_2rnnBV_EP100_L1e-4_mask_one etc.
[0.564103, 0.525641, 0.525641, ]
```

4x R_rm_2cnnBV_EP100_L1e-4_mask_one - 0.522436 (95% [0.296013, 0.748858]):

```
11290486.arien.ics.muni.cz.R_rm_2cnnBV_EP100_L1e-4_mask_one etc.
[0.576923, 0.576923, 0.282051, 0.653846, ]
```

4x R_rm_2rnncnnBV_EP100_L1e-4_mask_one - 0.352564 (95% [0.156095, 0.549033]):

```
11290487.arien.ics.muni.cz.R_rm_2rnncnnBV_EP100_L1e-4_mask_one etc.
[0.564103, 0.282051, 0.307692, 0.256410, ]
```

6x R_rm_2a51BV_EP100_L1e-4_mask_one - 0.544872 (95% [0.509488, 0.580256]):

```
11290488.arien.ics.muni.cz.R_rm_2a51BV_EP100_L1e-4_mask_one etc.
[0.589744, 0.564103, 0.551282, 0.564103, 0.500000, 0.500000, ]
```


Model Exploration
-----------------

### CNN check:

7x R_rm5_2cnnBV_EP100_L1e-4_mask - 0.500000 (95% [0.391693, 0.608307]):

```
11290473.arien.ics.muni.cz.R_rm5_2cnnBV_EP100_L1e-4_mask etc.
[0.360000, 0.600000, 0.400000, 0.580000, 0.620000, 0.600000, 0.340000, ]
```

6x R_rm1_2cnnBV_EP100_L1e-4_mask_c121212 - 0.283333 (95% [0.239316, 0.327350]):

```
11293382.arien.ics.muni.cz.R_rm1_2cnnBV_EP100_L1e-4_mask_c121212 etc.
[0.266667, 0.333333, 0.200000, 0.300000, 0.300000, 0.300000, ]
```

6x non-Siamese R_rm1_2cnnSBV_EP100_L1e-4_mask_c121212 - 0.361111 (95% [0.257308, 0.464915]):

```
11293383.arien.ics.muni.cz.R_rm1_2cnnSBV_EP100_L1e-4_mask_c121212 etc.
[0.466667, 0.266667, 0.400000, 0.200000, 0.366667, 0.466667, ]
```

6x R_rm5_2cnnBV_EP100_L1e-4_mask_i13d13 - 0.626667 (95% [0.580259, 0.673074]):

```
11310482.arien.ics.muni.cz.R_rm5_2cnnBV_EP100_L1e-4_mask_i13d13 etc.
[0.680000, 0.660000, 0.620000, 0.580000, 0.660000, 0.560000, ]
```

Neat!

### attn1511 check:

6x R_rm_2a51BV_EP100_L1e-4_mask_one - 0.544872 (95% [0.509488, 0.580256]):

6x R_rm_2a51BV_EP100_L1e-4_mask_one_1 - 0.348291 (95% [0.253339, 0.443242]):

```
11290497.arien.ics.muni.cz.R_rm_2a51BV_EP100_L1e-4_mask_one_1 etc.
[0.358974, 0.243590, 0.333333, 0.525641, 0.269231, 0.358974, ]
```

3x R_rm5_2a51BV_EP100_L1e-4_mask - 0.540000 (95% [0.432673, 0.647327]):

```
11290475.arien.ics.muni.cz.R_rm5_2a51BV_EP100_L1e-4_mask etc.
[0.560000, 0.580000, 0.480000, ]
```

4x R_rm5_2a51BV_EP100_L1e-4_mask_1 - 0.465000 (95% [0.373938, 0.556062]):

```
x.R_rm5_2a51BV_EP100_L1e-4_mask_1 etc.
[0.540000, 0.400000, 0.500000, 0.420000, ]
```

6x R_rm5_2a51BV_EP100_L1e-4_mask_fasgmn_crelu - 0.550000 (95% [0.500406, 0.599594]):

```
11304873.arien.ics.muni.cz.R_rm5_2a51BV_EP100_L1e-4_mask_fasgmn_crelu etc.
[0.580000, 0.600000, 0.600000, 0.540000, 0.480000, 0.500000, ]
```

6x R_rm5_2a51BV_EP100_L1e-5_mask_fasgmn_crelu - 0.576667 (95% [0.469359, 0.683974]):

```
11304877.arien.ics.muni.cz.R_rm5_2a51BV_EP100_L1e-5_mask_fasgmn_crelu etc.
[0.660000, 0.580000, 0.620000, 0.660000, 0.580000, 0.360000, ]
```

fasgmn ok.

8x R_rm5_2a51BV_EP100_L1e-4_mask_fasgmn_crelu_i13d13 - 0.552500 (95% [0.513343, 0.591657]):

```
11310469.arien.ics.muni.cz.R_rm5_2a51BV_EP100_L1e-4_mask_fasgmn_crelu_i13d13 etc.
[0.520000, 0.600000, 0.580000, 0.560000, 0.540000, 0.540000, 0.460000, 0.620000, ]
```

Dropout undecidable.

### RNNCNN check

6x R_rm5_2rnncnnBV_EP100_L1e-4_mask - 0.440000 (95% [0.308367, 0.571633]):

```
11290474.arien.ics.muni.cz.R_rm5_2rnncnnBV_EP100_L1e-4_mask etc.
[0.580000, 0.340000, 0.300000, 0.380000, 0.640000, 0.400000, ]
```

3x R_rm5_2rnncnnBV_EP100_L1e-4_mask_c121212 - 0.460000 (95% [0.099443, 0.820557]):

```
11299582.arien.ics.muni.cz.R_rm5_2rnncnnBV_EP100_L1e-4_mask_c121212 etc.
[0.320000, 0.660000, 0.400000, ]
```

4x R_rm5_2rnncnnBV_EP100_L1e-4_mask_i13d13 - 0.615000 (95% [0.567931, 0.662069]):

```
11310491.arien.ics.muni.cz.R_rm5_2rnncnnBV_EP100_L1e-4_mask_i13d13 etc.
[0.600000, 0.580000, 0.620000, 0.660000, ]
```

### RNN check

9x R_rm5_2rnnBV_EP100_L1e-4_mask - 0.551111 (95% [0.521133, 0.581089]):

```
11290472.arien.ics.muni.cz.R_rm5_2rnnBV_EP100_L1e-4_mask etc.
[0.540000, 0.600000, 0.600000, 0.560000, 0.540000, 0.600000, 0.500000, 0.520000, 0.500000, ]
```

6x R_rm5_2rnnBV_EP100_L1e-4_mask_one - 0.465986 (95% [0.375614, 0.556359]):

```
11299597.arien.ics.muni.cz.R_rm5_2rnnBV_EP100_L1e-4_mask_one etc.
[0.285714, 0.489796, 0.551020, 0.510204, 0.448980, 0.510204, ]
```

3x R_rm5_2rnnBV_EP100_L1e-4_mask_ranknet - 0.266667 (95% [0.182222, 0.351111]):

```
11299926.arien.ics.muni.cz.R_rm5_2rnnBV_EP100_L1e-4_mask_ranknet etc.
[0.280000, 0.220000, 0.300000, ]
```

6x R_rm5_2rnnBV_EP100_L1e-4_mask_ranknet_bal - 0.253333 (95% [0.230129, 0.276537]):

```
11299932.arien.ics.muni.cz.R_rm5_2rnnBV_EP100_L1e-4_mask_ranknet_bal etc.
[0.220000, 0.240000, 0.280000, 0.280000, 0.260000, 0.240000, ]
```

6x R_rm5_2rnnBV_EP100_L1e-5_mask - 0.573333 (95% [0.533757, 0.612910]):

```
11304854.arien.ics.muni.cz.R_rm5_2rnnBV_EP100_L1e-5_mask etc.
[0.580000, 0.520000, 0.620000, 0.540000, 0.560000, 0.620000, ]
```

5x R_rm5_2rnnBV_EP100_L1e-4_mask_i13d13 - 0.508000 (95% [0.424006, 0.591994]):

```
11304860.arien.ics.muni.cz.R_rm5_2rnnBV_EP100_L1e-4_mask_i13d13 etc.
[0.560000, 0.560000, 0.500000, 0.540000, 0.380000, ]
```

Rejecting i13d13 (from other models) not necessary.

7x R_rm5_2rnnBV_EP100_L1e-4_mask_i13d13_ranknet_balBS8 - 0.302857 (95% [0.243183, 0.362531]):

```
11311040.arien.ics.muni.cz.R_rm5_2rnnBV_EP100_L1e-4_mask_i13d13_ranknet_balBS8 etc.
[0.380000, 0.280000, 0.260000, 0.280000, 0.200000, 0.320000, 0.400000, ]
```

Contrastive training bad.

### Transfer check

4x R_urm_11299592rnnBV_EP100_mask_rmsprop_dot - 0.359375 (95% [0.285788, 0.432962]):

```
11305163.arien.ics.muni.cz.R_urm_11299592rnnBV_EP100_mask_rmsprop_dot etc.
[0.400000, 0.350000, 0.287500, 0.400000, ]
```

15x R_urm_11299592rnnBV_EP100_mask_rmsprop_mlp - 0.568333 (95% [0.555478, 0.581189]):

```
11305164.arien.ics.muni.cz.R_urm_11299592rnnBV_EP100_mask_rmsprop_mlp etc.
[0.562500, 0.587500, 0.537500, 0.575000, 0.575000, 0.625000, 0.575000, 0.575000, 0.550000, 0.587500, 0.562500, 0.587500, 0.537500, 0.537500, 0.550000, ]
```
