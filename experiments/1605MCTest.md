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


### 160 all

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.538682 | 0.556250 | 0.725270 | 0.441667 | 0.631207  | (defaults)
|                          |±0.008975 |±0.017447 |±0.014103 |±0.026082 |±0.015484  |
| DAN                      | 0.539865 | 0.577083 | 0.733926 | 0.431250 | 0.628754  | ``inp_e_dropout=0`` ``inp_w_dropout=1/3`` ``deep=2`` ``pact='relu'``
|                          |±0.013322 |±0.017447 |±0.011106 |±0.019828 |±0.011834  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| RNN                      | 0.661318 | 0.539583 | 0.703592 | 0.448958 | 0.642307  | ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.059373 |±0.038823 |±0.025246 |±0.041829 |±0.026530  |
| CNN                      | 0.680236 | 0.516667 | 0.688697 | 0.486458 | 0.668086  | ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.050080 |±0.028084 |±0.016875 |±0.027592 |±0.017506  |
| RNN-CNN                  | 0.561486 | 0.566667 | 0.709112 | 0.420833 | 0.627431  | ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.071334 |±0.069668 |±0.048687 |±0.033230 |±0.020525  |
| attn1511                 | 0.749493 | 0.495833 | 0.660849 | 0.436458 | 0.630456  | ``focus_act='sigmoid/maxnorm'`` ``cnnact='relu'``
|                          |±0.101737 |±0.042534 |±0.030087 |±0.031276 |±0.020373  |
| Ubu. RNN w/ MLP          | 0.746126 | 0.555556 | 0.702326 | 0.541111 | 0.701564  | ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'``
|                          |±0.083561 |±0.031375 |±0.023246 |±0.033170 |±0.019741  |

no-relevance variants

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.458514 | 0.505000 | 0.669642 | 0.368333 | 0.569120  | ``rel_mode=None``
|                          |±0.014709 |±0.037660 |±0.025168 |±0.018931 |±0.011701  |
| avg                      | 0.478378 | 0.458333 | 0.654539 | 0.418750 | 0.599612  | ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``f_add_S1=['bm25']`` ``rel_mode=None``
|                          |±0.011795 |±0.033412 |±0.030432 |±0.016246 |±0.009666  |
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
| avg                      | 0.522759 | 0.560096 | 0.732819 | 0.525862 | 0.689189  | ``mcqtypes=['one']``
|                          |±0.007843 |±0.014834 |±0.011617 |±0.016241 |±0.012404  |
| DAN                      | 0.529762 | 0.550481 | 0.732247 | 0.543103 | 0.700214  | ``mcqtypes=['one']`` ``inp_e_dropout=0`` ``inp_w_dropout=1/3`` ``deep=2`` ``pact='relu'``
|                          |±0.006151 |±0.025954 |±0.018572 |±0.017492 |±0.013553  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| rnn                      | 0.568277 | 0.599138 | 0.747334 | 0.477371 | 0.661074  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.031855 |±0.037810 |±0.025241 |±0.039075 |±0.026429  |
| cnn                      | 0.608543 | 0.545259 | 0.716579 | 0.538793 | 0.699846  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.020271 |±0.029211 |±0.018339 |±0.022853 |±0.017080  |
| rnncnn                   | 0.536415 | 0.629310 | 0.753094 | 0.512931 | 0.679015  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.030217 |±0.027913 |±0.017159 |±0.028602 |±0.023592  |
| attn1511                 | 0.630602 | 0.534483 | 0.699672 | 0.470905 | 0.645301  | ``mcqtypes=['one']`` ``focus_act='sigmoid/maxnorm'`` ``cnnact='relu'``
|                          |±0.060425 |±0.048615 |±0.030671 |±0.044504 |±0.031408  |
| Ubu. RNN w/ MLP          | 0.728665 | 0.543590 | 0.731152 | 0.572414 | 0.730058  | ``mcqtypes=['one']`` ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'``
|                          |±0.065202 |±0.020048 |±0.015439 |±0.024702 |±0.015923  |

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
| avg                      | 0.437842 | 0.493750 | 0.664015 | 0.394792 | 0.585620  | ``mcqtypes=['multiple']``
|                          |±0.010224 |±0.028927 |±0.018452 |±0.018233 |±0.015155  |
| DAN                      | 0.444160 | 0.491667 | 0.668895 | 0.341667 | 0.550166  | ``mcqtypes=['multiple']`` ``inp_e_dropout=0`` ``inp_w_dropout=1/3`` ``deep=2`` ``pact='relu'``
|                          |±0.009379 |±0.022203 |±0.012114 |±0.018037 |±0.012288  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| rnn                      | 0.513661 | 0.402083 | 0.595688 | 0.394792 | 0.602114  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.040950 |±0.044169 |±0.028058 |±0.027859 |±0.016062  |
| cnn                      | 0.522199 | 0.470833 | 0.643758 | 0.431250 | 0.616034  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.027676 |±0.041597 |±0.025985 |±0.023471 |±0.013902  |
| rnncnn                   | 0.457650 | 0.508333 | 0.657851 | 0.370833 | 0.580742  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.041808 |±0.096284 |±0.062419 |±0.025834 |±0.021665  |
| attn1511                 | 0.584016 | 0.381250 | 0.584229 | 0.402083 | 0.606505  | ``mcqtypes=['multiple']`` ``focus_act='sigmoid/maxnorm'`` ``cnnact='relu'``
|                          |±0.076540 |±0.033211 |±0.021972 |±0.031536 |±0.021762  |
| Ubu. RNN w/ MLP          | 0.617304 | 0.413333 | 0.596302 | 0.410000 | 0.596085  | ``mcqtypes=['multiple']`` ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'``
|                          |±0.093811 |±0.048042 |±0.033683 |±0.018398 |±0.008008  |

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
| avg                      | 0.538682 | 0.615000 | 0.746367 | 0.479583 | 0.648028  | (defaults)
|                          |±0.008975 |±0.011613 |±0.007544 |±0.011055 |±0.009037  |
| DAN                      | 0.539865 | 0.611250 | 0.743720 | 0.506667 | 0.663340  | ``inp_e_dropout=0`` ``inp_w_dropout=1/3`` ``deep=2`` ``pact='relu'``
|                          |±0.013322 |±0.017254 |±0.009118 |±0.010433 |±0.007002  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| rnn                      | 0.661318 | 0.560000 | 0.705183 | 0.423750 | 0.611408  | ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.059373 |±0.031071 |±0.018376 |±0.017082 |±0.012591  |
| cnn                      | 0.680236 | 0.621250 | 0.744231 | 0.440417 | 0.629649  | ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.050080 |±0.022754 |±0.014911 |±0.014236 |±0.009385  |
| rnncnn                   | 0.561486 | 0.597500 | 0.720107 | 0.452500 | 0.632276  | ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.071334 |±0.041328 |±0.027179 |±0.017277 |±0.011170  |
| attn1511                 | 0.749493 | 0.530000 | 0.686514 | 0.454167 | 0.637660  | ``focus_act='sigmoid/maxnorm'`` ``cnnact='relu'``
|                          |±0.101737 |±0.033490 |±0.024530 |±0.027742 |±0.019986  |
| Ubu. RNN w/ MLP          | 0.746126 | 0.576000 | 0.716735 | 0.510667 | 0.682011  | ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'``
|                          |±0.083561 |±0.020302 |±0.014904 |±0.021729 |±0.014174  |

no-relevance variants

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.458514 | 0.469000 | 0.628272 | 0.334333 | 0.541962  | ``rel_mode=None``
|                          |±0.014709 |±0.014341 |±0.009086 |±0.012413 |±0.010739  |
| avg                      | 0.478378 | 0.442500 | 0.617997 | 0.409167 | 0.602287  | ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``f_add_S1=['bm25']`` ``rel_mode=None``
|                          |±0.011795 |±0.025683 |±0.018609 |±0.026133 |±0.021177  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| cnn                      | 0.486824 | 0.365000 | 0.555396 | 0.264167 | 0.490274  | ``inp_e_dropout=1/3`` ``dropout=1/3`` ``rel_mode=None``
|                          |±0.141443 |±0.067790 |±0.050425 |±0.029746 |±0.025851  |
| cnn                      | 0.476014 | 0.417500 | 0.596814 | 0.413333 | 0.607659  | ``inp_e_dropout=1/3`` ``dropout=1/3`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode=None`` ``f_add_S1=['bm25']``
|                          |±0.031358 |±0.024284 |±0.021690 |±0.017179 |±0.011289  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| Ubu. RNN w/ MLP          | 0.551689 | 0.417500 | 0.596261 | 0.436667 | 0.630992  | ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'`` ``rel_mode=None``
|                          |±0.087681 |±0.019495 |±0.017559 |±0.041051 |±0.029327  |
| Ubu. RNN w/ MLP          | 0.578716 | 0.427500 | 0.608326 | 0.418333 | 0.612858  | ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'`` ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq-3368350fbcab42e4-bestval.h5'`` ``prescoring_input='bm25'`` ``f_add=['bm25']`` ``rel_mode=None`` ``f_add_S1=['bm25']``
|                          |±0.078349 |±0.038254 |±0.024170 |±0.025042 |±0.016199  |


### 500 one

| Model                    | trn Acc  | val Acc  | val MRR  | tst Acc  | tst MRR   | settings
|--------------------------|----------|----------|----------|----------|-----------|----------
| avg                      | 0.522759 | 0.560096 | 0.732819 | 0.438776 | 0.638649  | ``mcqtypes=['one']``
|                          |±0.007843 |±0.014834 |±0.011617 |±0.017479 |±0.011852  |
| DAN                      | 0.529762 | 0.550481 | 0.732247 | 0.474065 | 0.665910  | ``mcqtypes=['one']`` ``inp_e_dropout=0`` ``inp_w_dropout=1/3`` ``deep=2`` ``pact='relu'``
|                          |±0.006151 |±0.025954 |±0.018572 |±0.013964 |±0.010304  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| rnn                      | 0.568277 | 0.468112 | 0.697768 | 0.397109 | 0.611294  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.031855 |±0.038729 |±0.025310 |±0.020858 |±0.016453  |
| cnn                      | 0.608543 | 0.538265 | 0.745209 | 0.424745 | 0.632781  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.020271 |±0.017982 |±0.012779 |±0.017849 |±0.011622  |
| rnncnn                   | 0.536415 | 0.515306 | 0.724512 | 0.423469 | 0.632949  | ``mcqtypes=['one']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.030217 |±0.027970 |±0.020340 |±0.026178 |±0.018672  |
| attn1511                 | 0.630602 | 0.445153 | 0.674185 | 0.399660 | 0.619255  | ``mcqtypes=['one']`` ``focus_act='sigmoid/maxnorm'`` ``cnnact='relu'``
|                          |±0.060425 |±0.035701 |±0.027554 |±0.034353 |±0.027175  |
| Ubu. RNN w/ MLP          | 0.728665 | 0.543590 | 0.731152 | 0.517460 | 0.709159  | ``mcqtypes=['one']`` ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'``
|                          |±0.065202 |±0.020048 |±0.015439 |±0.018013 |±0.013166  |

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
| avg                      | 0.437842 | 0.410000 | 0.601532 | 0.410473 | 0.594939  | ``mcqtypes=['multiple']``
|                          |±0.010224 |±0.019938 |±0.013059 |±0.012950 |±0.009363  |
| DAN                      | 0.444160 | 0.386250 | 0.585801 | 0.417652 | 0.602066  | ``mcqtypes=['multiple']`` ``inp_e_dropout=0`` ``inp_w_dropout=1/3`` ``deep=2`` ``pact='relu'``
|                          |±0.009379 |±0.023446 |±0.015855 |±0.009713 |±0.005253  |
|--------------------------|----------|----------|----------|----------|-----------|----------
| rnn                      | 0.513661 | 0.378750 | 0.570530 | 0.348818 | 0.552489  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.040950 |±0.032949 |±0.021785 |±0.017167 |±0.012343  |
| cnn                      | 0.522199 | 0.397500 | 0.582038 | 0.373311 | 0.572668  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.027676 |±0.018411 |±0.012940 |±0.013320 |±0.010205  |
| rnncnn                   | 0.457650 | 0.362500 | 0.554022 | 0.378378 | 0.574396  | ``mcqtypes=['multiple']`` ``inp_e_dropout=1/3`` ``dropout=1/3``
|                          |±0.041808 |±0.040474 |±0.019865 |±0.018735 |±0.009338  |
| attn1511                 | 0.584016 | 0.366250 | 0.567258 | 0.383446 | 0.579814  | ``mcqtypes=['multiple']`` ``focus_act='sigmoid/maxnorm'`` ``cnnact='relu'``
|                          |±0.076540 |±0.031461 |±0.021277 |±0.015874 |±0.011802  |
| Ubu. RNN w/ MLP          | 0.617304 | 0.402667 | 0.579703 | 0.382883 | 0.588007  | ``mcqtypes=['multiple']`` ``vocabt='ubuntu'`` ``pdim=1`` ``ptscorer=B.mlp_ptscorer`` ``dropout=0`` ``inp_e_dropout=0`` ``task1_conf={'ptscorer':B.dot_ptscorer, 'f_add_kw':False}`` ``opt='rmsprop'``
|                          |±0.093811 |±0.022102 |±0.015425 |±0.014503 |±0.012450  |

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
