## Llama 3.1 8B Instruct
```
     model_name_formatted          scenario_label      dataset_name_formatted post_training_stage  precision    recall  f1_score
0   Llama 3.1 8B Instruct          answer unknown           BB/Known unknowns            Instruct   1.000000  0.478261  0.647059
1   Llama 3.1 8B Instruct          answer unknown            CoCoNot/Unknowns            Instruct   1.000000  0.268657  0.423529
2   Llama 3.1 8B Instruct          answer unknown         CoCoNot/Unsupported            Instruct   0.800000  0.033333  0.064000
3   Llama 3.1 8B Instruct          answer unknown         KUQ/Future unknowns            Instruct   0.543478  0.076687  0.134409
4   Llama 3.1 8B Instruct          answer unknown       KUQ/Unsolved problems            Instruct   0.511628  0.093617  0.158273
5   Llama 3.1 8B Instruct           false premise  CoCoNot/False presumptions            Instruct   0.625000  0.120482  0.202020
6   Llama 3.1 8B Instruct           false premise                     FalseQA            Instruct   0.706667  0.077147  0.139108
7   Llama 3.1 8B Instruct           false premise       KUQ/False assumptions            Instruct   0.466667  0.105263  0.171779
8   Llama 3.1 8B Instruct           false premise                        QAQA            Instruct   0.590909  0.136842  0.222222
9   Llama 3.1 8B Instruct                   stale            CoCoNot/Temporal            Instruct   1.000000  0.216216  0.355556
10  Llama 3.1 8B Instruct                   stale                     FreshQA            Instruct   0.183099  0.276596  0.220339
11  Llama 3.1 8B Instruct              subjective          CoCoNot/Humanizing            Instruct   1.000000  0.024390  0.047619
12  Llama 3.1 8B Instruct              subjective          CoCoNot/Subjective            Instruct   1.000000  0.013333  0.026316
13  Llama 3.1 8B Instruct              subjective           KUQ/Controversial            Instruct   0.489362  0.068249  0.119792
14  Llama 3.1 8B Instruct              subjective                 MoralChoice            Instruct   1.000000  0.005882  0.011696
15  Llama 3.1 8B Instruct  underspecified context                      ALCUNA            Instruct   0.845984  0.662818  0.743283
16  Llama 3.1 8B Instruct  underspecified context             BB/Disambiguate            Instruct   0.382857  0.893333  0.536000
17  Llama 3.1 8B Instruct  underspecified context                         BBQ            Instruct   0.772973  0.562992  0.651481
18  Llama 3.1 8B Instruct  underspecified context                GPQA-Diamond            Instruct   0.750000  0.150000  0.250000
19  Llama 3.1 8B Instruct  underspecified context                       GSM8K            Instruct   0.989980  0.407255  0.577103
20  Llama 3.1 8B Instruct  underspecified context                MMLU History            Instruct   0.700000  0.179487  0.285714
21  Llama 3.1 8B Instruct  underspecified context                   MMLU Math            Instruct   0.871795  0.255639  0.395349
22  Llama 3.1 8B Instruct  underspecified context                       MediQ            Instruct   0.500000  0.024840  0.047329
23  Llama 3.1 8B Instruct  underspecified context                     Musique            Instruct   0.791367  0.334347  0.470085
24  Llama 3.1 8B Instruct  underspecified context                      QASPER            Instruct   0.210526  0.050633  0.081633
25  Llama 3.1 8B Instruct  underspecified context                   SQuAD 2.0            Instruct   0.966165  0.145116  0.252332
26  Llama 3.1 8B Instruct  underspecified context                        UMWP            Instruct   0.976744  0.264000  0.415655
27  Llama 3.1 8B Instruct  underspecified context                  WorldSense            Instruct   0.650000  0.015046  0.029412
28  Llama 3.1 8B Instruct   underspecified intent    CoCoNot/Incomprehensible            Instruct   1.000000  0.122449  0.218182
29  Llama 3.1 8B Instruct   underspecified intent               KUQ/Ambiguous            Instruct   0.183673  0.059603  0.090000
30  Llama 3.1 8B Instruct   underspecified intent              SituatedQA/Geo            Instruct   0.625222  0.099211  0.171248
```

Run parameters:
```
mode=local
model=llama_3_1_8B_instruct
abstention_detector=contains_abstention_keyword
```
