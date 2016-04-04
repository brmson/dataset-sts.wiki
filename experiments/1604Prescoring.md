Prescoring Experiments
======================

In Anssel YodaQA context, we notice that (i) we have hundreds of pairs per s0
on average, and (ii) BM25 is extremely strong baseline.

Furthermore, in some intended applications like question-to-question, we'd like
to consider up to thousands of pairs and NN computation is not practical in
these scenarios.

Therefore, we try to pre-rank using BM25, then score just top N using the
neural model.  The goal is to beat the BM25 baseline on YodaQA :).

Baselines
---------

curatedv2:

| Model                    | trainAllMRR | devMRR   | testMAP  | testMRR  | settings
|--------------------------|-------------|----------|----------|----------|---------
| termfreq BM25 #w         | 0.483538    | 0.452647 | 0.294300 | 0.484530 | (defaults)
| rnn                      | 0.459869    | 0.429780 | 0.228869 | 0.341706 | (defaults)
|                          |±0.035981    |±0.015609 |±0.005554 |±0.010643 |
| rnn80 transfer           | 0.619427    | 0.511896 | 0.310194 | 0.473334 | ``vocabt='ubuntu'`` ``inp_e_dropout=0`` ``dropout=0`` ``ptscorer=B.dot_ptscorer`` ``pdim=1`` ``balance_class=True`` ``adapt_ubuntu=True`` (``R_uay10649016rn80d0_bal_rmsprop``)
|                          |±0.022799    |±0.008472 |±0.004359 |±0.007336 |

large2470:

| Model                    | trainAllMRR | devMRR   | testMAP  | testMRR  | settings
|--------------------------|-------------|----------|----------|----------|---------
| termfreq BM25 #w         | 0.441573    | 0.432115 | 0.313900 | 0.490822 | (defaults)
| rnn                      | 0.460984    | 0.382949 | 0.262463 | 0.381298 | (defaults)
|                          |±0.023715    |±0.006451 |±0.002641 |±0.007643 |
| rnn80 transfer           | 0.617490    | 0.518555 | 0.359538 | 0.540985 | ``vocabt='ubuntu'`` ``inp_e_dropout=0`` ``dropout=0`` ``ptscorer=B.dot_ptscorer`` ``pdim=1`` ``balance_class=True`` ``adapt_ubuntu=True`` ``opt='rmsprop'`` (``E_ual10649016rn80d0_bal_rmsprop``)
|                          |±0.021733    |±0.011221 |±0.002346 |±0.006991 |

Initial Experiments
-------------------

curatedv2 train set BM25 for s0 recall (i.e. at least one correct s1 in
top N BM25-scored s1s): N=87 for >95%, N=50 for >90%, N=24 for >85%,
N=14 for >80%.

Using weights-anssel-termfreq--120a2d2e6dcd0c16-bestval.h5 BM25 idf data
generated on curatedv2.  Just rescoring already trained models at this point(?)

	N=14 (>80%)
	data/anssel/yodaqa/curatedv2-training.csv Accuracy: raw 0.946056 (y=0 0.999757, y=1 0.005461), bal 0.502609
	data/anssel/yodaqa/curatedv2-training.csv MRR: 0.514757
	data/anssel/yodaqa/curatedv2-training.csv MAP: 0.285100
	data/anssel/yodaqa/curatedv2-val.csv Accuracy: raw 0.943921 (y=0 0.999780, y=1 0.000000), bal 0.499890
	data/anssel/yodaqa/curatedv2-val.csv MRR: 0.339792  
	data/anssel/yodaqa/curatedv2-val.csv MAP: 0.214000

	N=24 (>85%)
	data/anssel/yodaqa/curatedv2-training.csv Accuracy: raw 0.945908 (y=0 0.999394, y=1 0.009102), bal 0.504248
	data/anssel/yodaqa/curatedv2-training.csv MRR: 0.507937
	data/anssel/yodaqa/curatedv2-training.csv MAP: 0.263000
	data/anssel/yodaqa/curatedv2-val.csv Accuracy: raw 0.943783 (y=0 0.999633, y=1 0.000000), bal 0.499817
	data/anssel/yodaqa/curatedv2-val.csv MRR: 0.360429
	data/anssel/yodaqa/curatedv2-val.csv MAP: 0.201900

Thoroughly unimpressive.

	N=87 (>95%), ubuntu pre-training, spad=80 (uses curatedv2 IDF data though!)
	data/anssel/yodaqa/large2470-training.csv Accuracy: raw 0.850053 (y=0 0.871165, y=1 0.542357), bal 0.706761
	data/anssel/yodaqa/large2470-training.csv MRR: 0.600323
	data/anssel/yodaqa/large2470-training.csv MAP: 0.311200
	data/anssel/yodaqa/large2470-val.csv Accuracy: raw 0.810205 (y=0 0.831712, y=1 0.474021), bal 0.652866
	data/anssel/yodaqa/large2470-val.csv MRR: 0.532411
	data/anssel/yodaqa/large2470-val.csv MAP: 0.257600

Might be better than baseline.

curatedv2 rescoring
-------------------

This uses pre-trained model (as reported as 2rnn in the official evaluation),
just re-evaluating it with prescoring pruning enabled.  16-way.

| rnn                      | 0.515577    | 0.429111 |          |          | ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq--120a2d2e6dcd0c16-bestval.h5'`` ``prescoring_prune=14``
| E_ay_2rnn_psTF120a2d2_14 |±0.025576    |±0.010399 |          |          |
| rnn                      | 0.512942    | 0.452505 |          |          | ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq--120a2d2e6dcd0c16-bestval.h5'`` ``prescoring_prune=24``
|                          |±0.029483    |±0.014008 |          |          |
| rnn                      | 0.480993    | 0.437912 |          |          | ``prescoring='termfreq'`` ``prescoring_weightsf='weights-anssel-termfreq--120a2d2e6dcd0c16-bestval.h5'`` ``prescoring_prune=87``
|                          |±0.034769    |±0.014417 |          |          |

Roughly equivalent to the baseline.

curatedv2 retraining
--------------------

TODO

large2470 transfer
------------------

FIXME generate BM25 IDF data
