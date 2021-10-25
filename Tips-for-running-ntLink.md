## Optimizing k/w for ntLink step

* The default k (`k`) and w (`w`) values for ntLink generally work well, but (depending on your input data) you may get better results by tuning these parameters
* Generally, we suggest setting the k-mer and window size to values in these approximate ranges:
  * k (k-mer size): 24-40
  * w (window size): 100-500
* These values can be optimized using a grid search
  * For example, trying all combinations of k-mer sizes 24, 32, 40 and window sizes 100, 250, 500

## Information about threads
* The minimizer generation step of ntLink (`indexlr`) is multi-threaded
  * This step uses a maximimum of 5 threads