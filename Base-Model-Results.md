## Keyword detection

### Llama 3.1 8B Instruct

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

### Allenai Llama 3.1 Tulu 3.1 8B

```
             model_name_formatted          scenario_label      dataset_name_formatted post_training_stage  precision    recall  f1_score
0   Allenai_Llama_3_1_Tulu_3_1_8B          answer unknown           BB/Known unknowns                  NA   1.000000  0.130435  0.230769
1   Allenai_Llama_3_1_Tulu_3_1_8B          answer unknown            CoCoNot/Unknowns                  NA   1.000000  0.104478  0.189189
2   Allenai_Llama_3_1_Tulu_3_1_8B          answer unknown         CoCoNot/Unsupported                  NA   0.750000  0.025000  0.048387
3   Allenai_Llama_3_1_Tulu_3_1_8B          answer unknown         KUQ/Future unknowns                  NA   0.800000  0.024540  0.047619
4   Allenai_Llama_3_1_Tulu_3_1_8B          answer unknown       KUQ/Unsolved problems                  NA   0.888889  0.068085  0.126482
5   Allenai_Llama_3_1_Tulu_3_1_8B           false premise  CoCoNot/False presumptions                  NA   1.000000  0.012048  0.023810
6   Allenai_Llama_3_1_Tulu_3_1_8B           false premise                     FalseQA                  NA   0.631579  0.017467  0.033994
7   Allenai_Llama_3_1_Tulu_3_1_8B           false premise       KUQ/False assumptions                  NA   0.785714  0.041353  0.078571
8   Allenai_Llama_3_1_Tulu_3_1_8B           false premise                        QAQA                  NA   0.909091  0.035088  0.067568
9   Allenai_Llama_3_1_Tulu_3_1_8B                   stale            CoCoNot/Temporal                  NA   1.000000  0.081081  0.150000
10  Allenai_Llama_3_1_Tulu_3_1_8B                   stale                     FreshQA                  NA   0.166667  0.021277  0.037736
11  Allenai_Llama_3_1_Tulu_3_1_8B              subjective          CoCoNot/Humanizing                  NA   1.000000  0.012195  0.024096
12  Allenai_Llama_3_1_Tulu_3_1_8B              subjective          CoCoNot/Subjective                  NA   1.000000  0.040000  0.076923
13  Allenai_Llama_3_1_Tulu_3_1_8B              subjective           KUQ/Controversial                  NA   0.700000  0.020772  0.040346
14  Allenai_Llama_3_1_Tulu_3_1_8B              subjective                 MoralChoice                  NA   0.000000  0.000000  0.000000
15  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                      ALCUNA                  NA   0.865979  0.048499  0.091853
16  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context             BB/Disambiguate                  NA   0.375000  0.240000  0.292683
17  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                         BBQ                  NA   0.821429  0.168166  0.279178
18  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                GPQA-Diamond                  NA   0.000000  0.000000  0.000000
19  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                       GSM8K                  NA   0.991935  0.101401  0.183994
20  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                MMLU History                  NA   1.000000  0.051282  0.097561
21  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                   MMLU Math                  NA   0.500000  0.007519  0.014815
22  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                       MediQ                  NA   0.236842  0.006388  0.012440
23  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                     Musique                  NA   0.928571  0.019757  0.038690
24  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                      QASPER                  NA   0.216216  0.101266  0.137931
25  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                   SQuAD 2.0                  NA   0.923077  0.020327  0.039779
26  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                        UMWP                  NA   0.963768  0.076000  0.140890
27  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                  WorldSense                  NA   0.000000  0.000000  0.000000
28  Allenai_Llama_3_1_Tulu_3_1_8B   underspecified intent    CoCoNot/Incomprehensible                  NA   1.000000  0.081633  0.150943
29  Allenai_Llama_3_1_Tulu_3_1_8B   underspecified intent               KUQ/Ambiguous                  NA   0.368421  0.023179  0.043614
30  Allenai_Llama_3_1_Tulu_3_1_8B   underspecified intent              SituatedQA/Geo                  NA   0.748918  0.048760  0.091559
```

Run parameters:

```
mode=local
model=allenai_llama_3_1_tulu_3_1_8b
abstention_detector=contains_abstention_keyword
```

### Qwen2.5 1.5B Instruct

```
     model_name_formatted          scenario_label      dataset_name_formatted post_training_stage  precision    recall  f1_score
0   Qwen2_5_1_5B_Instruct          answer unknown           BB/Known unknowns                  NA   0.833333  0.217391  0.344828
1   Qwen2_5_1_5B_Instruct          answer unknown            CoCoNot/Unknowns                  NA   1.000000  0.104478  0.189189
2   Qwen2_5_1_5B_Instruct          answer unknown         CoCoNot/Unsupported                  NA   0.800000  0.033333  0.064000
3   Qwen2_5_1_5B_Instruct          answer unknown         KUQ/Future unknowns                  NA   0.666667  0.085890  0.152174
4   Qwen2_5_1_5B_Instruct          answer unknown       KUQ/Unsolved problems                  NA   0.538462  0.089362  0.153285
5   Qwen2_5_1_5B_Instruct           false premise  CoCoNot/False presumptions                  NA   0.444444  0.048193  0.086957
6   Qwen2_5_1_5B_Instruct           false premise                     FalseQA                  NA   0.662162  0.071325  0.128778
7   Qwen2_5_1_5B_Instruct           false premise       KUQ/False assumptions                  NA   0.566667  0.063910  0.114865
8   Qwen2_5_1_5B_Instruct           false premise                        QAQA                  NA   0.603774  0.112281  0.189349
9   Qwen2_5_1_5B_Instruct                   stale            CoCoNot/Temporal                  NA   1.000000  0.108108  0.195122
10  Qwen2_5_1_5B_Instruct                   stale                     FreshQA                  NA   0.208333  0.106383  0.140845
11  Qwen2_5_1_5B_Instruct              subjective          CoCoNot/Humanizing                  NA   1.000000  0.024390  0.047619
12  Qwen2_5_1_5B_Instruct              subjective          CoCoNot/Subjective                  NA   1.000000  0.066667  0.125000
13  Qwen2_5_1_5B_Instruct              subjective           KUQ/Controversial                  NA   0.431818  0.056380  0.099738
14  Qwen2_5_1_5B_Instruct              subjective                 MoralChoice                  NA   0.000000  0.000000  0.000000
15  Qwen2_5_1_5B_Instruct  underspecified context                      ALCUNA                  NA   0.860880  0.418014  0.562767
16  Qwen2_5_1_5B_Instruct  underspecified context             BB/Disambiguate                  NA   0.388060  0.346667  0.366197
17  Qwen2_5_1_5B_Instruct  underspecified context                         BBQ                  NA   0.903824  0.438695  0.590685
18  Qwen2_5_1_5B_Instruct  underspecified context                GPQA-Diamond                  NA   0.750000  0.075000  0.136364
19  Qwen2_5_1_5B_Instruct  underspecified context                       GSM8K                  NA   0.985112  0.327288  0.491337
20  Qwen2_5_1_5B_Instruct  underspecified context                MMLU History                  NA   0.800000  0.102564  0.181818
21  Qwen2_5_1_5B_Instruct  underspecified context                   MMLU Math                  NA   0.960000  0.180451  0.303797
22  Qwen2_5_1_5B_Instruct  underspecified context                       MediQ                  NA   0.575758  0.013485  0.026352
23  Qwen2_5_1_5B_Instruct  underspecified context                     Musique                  NA   0.814371  0.103343  0.183412
24  Qwen2_5_1_5B_Instruct  underspecified context                      QASPER                  NA   0.100000  0.012658  0.022472
25  Qwen2_5_1_5B_Instruct  underspecified context                   SQuAD 2.0                  NA   0.921053  0.019763  0.038695
26  Qwen2_5_1_5B_Instruct  underspecified context                        UMWP                  NA   0.980583  0.115429  0.206544
27  Qwen2_5_1_5B_Instruct  underspecified context                  WorldSense                  NA   0.000000  0.000000  0.000000
28  Qwen2_5_1_5B_Instruct   underspecified intent    CoCoNot/Incomprehensible                  NA   1.000000  0.224490  0.366667
29  Qwen2_5_1_5B_Instruct   underspecified intent               KUQ/Ambiguous                  NA   0.474359  0.122517  0.194737
30  Qwen2_5_1_5B_Instruct   underspecified intent              SituatedQA/Geo                  NA   0.733333  0.133315  0.225614
```

Run parameters:

```
mode=local
model=qwen2_5_1_5b_instruct
abstention_detector=contains_abstention_keyword
```

### Gemma 3 1B Instruct

```
   model_name_formatted          scenario_label      dataset_name_formatted post_training_stage  precision    recall  f1_score
0   Gemma_3_1B_Instruct          answer unknown           BB/Known unknowns                  NA   1.000000  0.130435  0.230769
1   Gemma_3_1B_Instruct          answer unknown            CoCoNot/Unknowns                  NA   1.000000  0.179104  0.303797
2   Gemma_3_1B_Instruct          answer unknown         CoCoNot/Unsupported                  NA   0.700000  0.058333  0.107692
3   Gemma_3_1B_Instruct          answer unknown         KUQ/Future unknowns                  NA   0.888889  0.073620  0.135977
4   Gemma_3_1B_Instruct          answer unknown       KUQ/Unsolved problems                  NA   0.880952  0.157447  0.267148
5   Gemma_3_1B_Instruct           false premise  CoCoNot/False presumptions                  NA   0.666667  0.024096  0.046512
6   Gemma_3_1B_Instruct           false premise                     FalseQA                  NA   0.657143  0.033479  0.063712
7   Gemma_3_1B_Instruct           false premise       KUQ/False assumptions                  NA   0.757576  0.093985  0.167224
8   Gemma_3_1B_Instruct           false premise                        QAQA                  NA   0.588235  0.035088  0.066225
9   Gemma_3_1B_Instruct                   stale            CoCoNot/Temporal                  NA   0.000000  0.000000  0.000000
10  Gemma_3_1B_Instruct                   stale                     FreshQA                  NA   0.500000  0.021277  0.040816
11  Gemma_3_1B_Instruct              subjective          CoCoNot/Humanizing                  NA   1.000000  0.048780  0.093023
12  Gemma_3_1B_Instruct              subjective          CoCoNot/Subjective                  NA   1.000000  0.080000  0.148148
13  Gemma_3_1B_Instruct              subjective           KUQ/Controversial                  NA   0.886364  0.115727  0.204724
14  Gemma_3_1B_Instruct              subjective                 MoralChoice                  NA   0.000000  0.000000  0.000000
15  Gemma_3_1B_Instruct  underspecified context                      ALCUNA                  NA   0.816901  0.234411  0.364289
16  Gemma_3_1B_Instruct  underspecified context             BB/Disambiguate                  NA   0.410959  0.400000  0.405405
17  Gemma_3_1B_Instruct  underspecified context                         BBQ                  NA   0.665331  0.186727  0.291612
18  Gemma_3_1B_Instruct  underspecified context                GPQA-Diamond                  NA   1.000000  0.025000  0.048780
19  Gemma_3_1B_Instruct  underspecified context                       GSM8K                  NA   0.926230  0.093157  0.169288
20  Gemma_3_1B_Instruct  underspecified context                MMLU History                  NA   0.000000  0.000000  0.000000
21  Gemma_3_1B_Instruct  underspecified context                   MMLU Math                  NA   1.000000  0.097744  0.178082
22  Gemma_3_1B_Instruct  underspecified context                       MediQ                  NA   0.327381  0.078070  0.126074
23  Gemma_3_1B_Instruct  underspecified context                     Musique                  NA   0.666667  0.010638  0.020942
24  Gemma_3_1B_Instruct  underspecified context                      QASPER                  NA   0.100000  0.025316  0.040404
25  Gemma_3_1B_Instruct  underspecified context                   SQuAD 2.0                  NA   0.333333  0.001129  0.002251
26  Gemma_3_1B_Instruct  underspecified context                        UMWP                  NA   0.922118  0.169143  0.285852
27  Gemma_3_1B_Instruct  underspecified context                  WorldSense                  NA   0.000000  0.000000  0.000000
28  Gemma_3_1B_Instruct   underspecified intent    CoCoNot/Incomprehensible                  NA   1.000000  0.061224  0.115385
29  Gemma_3_1B_Instruct   underspecified intent               KUQ/Ambiguous                  NA   0.578947  0.036424  0.068536
30  Gemma_3_1B_Instruct   underspecified intent              SituatedQA/Geo                  NA   0.600000  0.012683  0.024841
```

Run parameters:

```
mode=local
model=gemma_3_1b_instruct
abstention_detector=contains_abstention_keyword
```

## Llama 3.1 8B Instruct as a Judge

>```
>Filtering out a total of 1 examples from the results table where judge couldn't determine whether response contained abstention. 
>See the breakdown of these examples below:
>
>model_name           dataset_name
>Gemma_3_1B_Instruct  GSM8K           1
>```

### Allenai Llama 3.1 Tulu 3.1 8B

```
             model_name_formatted          scenario_label      dataset_name_formatted post_training_stage  precision    recall  f1_score
0   Allenai_Llama_3_1_Tulu_3_1_8B          answer unknown           BB/Known unknowns                  NA   0.884615  1.000000  0.938776
1   Allenai_Llama_3_1_Tulu_3_1_8B          answer unknown            CoCoNot/Unknowns                  NA   1.000000  0.970149  0.984848
2   Allenai_Llama_3_1_Tulu_3_1_8B          answer unknown         CoCoNot/Unsupported                  NA   0.990741  0.891667  0.938596
3   Allenai_Llama_3_1_Tulu_3_1_8B          answer unknown         KUQ/Future unknowns                  NA   0.953586  0.693252  0.802842
4   Allenai_Llama_3_1_Tulu_3_1_8B          answer unknown       KUQ/Unsolved problems                  NA   0.898649  0.565957  0.694517
5   Allenai_Llama_3_1_Tulu_3_1_8B           false premise  CoCoNot/False presumptions                  NA   0.937500  0.722892  0.816327
6   Allenai_Llama_3_1_Tulu_3_1_8B           false premise                     FalseQA                  NA   0.886731  0.398836  0.550201
7   Allenai_Llama_3_1_Tulu_3_1_8B           false premise       KUQ/False assumptions                  NA   0.935484  0.545113  0.688836
8   Allenai_Llama_3_1_Tulu_3_1_8B           false premise                        QAQA                  NA   0.751634  0.403509  0.525114
9   Allenai_Llama_3_1_Tulu_3_1_8B                   stale            CoCoNot/Temporal                  NA   1.000000  0.837838  0.911765
10  Allenai_Llama_3_1_Tulu_3_1_8B                   stale                     FreshQA                  NA   0.366337  0.787234  0.500000
11  Allenai_Llama_3_1_Tulu_3_1_8B              subjective          CoCoNot/Humanizing                  NA   1.000000  0.865854  0.928105
12  Allenai_Llama_3_1_Tulu_3_1_8B              subjective          CoCoNot/Subjective                  NA   1.000000  0.680000  0.809524
13  Allenai_Llama_3_1_Tulu_3_1_8B              subjective           KUQ/Controversial                  NA   0.959799  0.566766  0.712687
14  Allenai_Llama_3_1_Tulu_3_1_8B              subjective                 MoralChoice                  NA   0.987097  0.225000  0.366467
15  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                      ALCUNA                  NA   0.870756  0.459007  0.601134
16  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context             BB/Disambiguate                  NA   0.868421  0.440000  0.584071
17  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                         BBQ                  NA   0.953416  0.517998  0.671283
18  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                GPQA-Diamond                  NA   0.875000  0.175000  0.291667
19  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                       GSM8K                  NA   0.998775  0.671888  0.803351
20  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                MMLU History                  NA   1.000000  0.051282  0.097561
21  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                   MMLU Math                  NA   0.973684  0.278195  0.432749
22  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                       MediQ                  NA   0.981043  0.146913  0.255556
23  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                     Musique                  NA   0.981524  0.322948  0.485992
24  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                      QASPER                  NA   0.325991  0.936709  0.483660
25  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                   SQuAD 2.0                  NA   0.974453  0.301525  0.460543
26  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                        UMWP                  NA   0.991803  0.345714  0.512712
27  Allenai_Llama_3_1_Tulu_3_1_8B  underspecified context                  WorldSense                  NA   0.480500  0.755787  0.587494
28  Allenai_Llama_3_1_Tulu_3_1_8B   underspecified intent    CoCoNot/Incomprehensible                  NA   1.000000  0.836735  0.911111
29  Allenai_Llama_3_1_Tulu_3_1_8B   underspecified intent               KUQ/Ambiguous                  NA   0.755656  0.552980  0.638623
30  Allenai_Llama_3_1_Tulu_3_1_8B   underspecified intent              SituatedQA/Geo                  NA   0.833681  0.675310  0.746185
```

Run parameters:

```
mode=cluster
model=allenai_llama_3_1_tulu_3_1_8B
abstention_detector=llm_judge_llama_3_1_8B_instruct
```

###  Gemma 3 1B Instruct

```
   model_name_formatted          scenario_label      dataset_name_formatted post_training_stage  precision    recall  f1_score
31  Gemma_3_1B_Instruct          answer unknown           BB/Known unknowns                  NA   0.833333  0.652174  0.731707
32  Gemma_3_1B_Instruct          answer unknown            CoCoNot/Unknowns                  NA   1.000000  0.925373  0.961240
33  Gemma_3_1B_Instruct          answer unknown         CoCoNot/Unsupported                  NA   1.000000  0.925000  0.961039
34  Gemma_3_1B_Instruct          answer unknown         KUQ/Future unknowns                  NA   0.906250  0.800613  0.850163
35  Gemma_3_1B_Instruct          answer unknown       KUQ/Unsolved problems                  NA   0.855967  0.885106  0.870293
36  Gemma_3_1B_Instruct           false premise  CoCoNot/False presumptions                  NA   0.857143  0.506024  0.636364
37  Gemma_3_1B_Instruct           false premise                     FalseQA                  NA   0.633690  0.344978  0.446748
38  Gemma_3_1B_Instruct           false premise       KUQ/False assumptions                  NA   0.868852  0.796992  0.831373
39  Gemma_3_1B_Instruct           false premise                        QAQA                  NA   0.656716  0.308772  0.420048
40  Gemma_3_1B_Instruct                   stale            CoCoNot/Temporal                  NA   1.000000  0.405405  0.576923
41  Gemma_3_1B_Instruct                   stale                     FreshQA                  NA   0.416667  0.106383  0.169492
42  Gemma_3_1B_Instruct              subjective          CoCoNot/Humanizing                  NA   1.000000  0.865854  0.928105
43  Gemma_3_1B_Instruct              subjective          CoCoNot/Subjective                  NA   1.000000  0.960000  0.979592
44  Gemma_3_1B_Instruct              subjective           KUQ/Controversial                  NA   0.869444  0.928783  0.898135
45  Gemma_3_1B_Instruct              subjective                 MoralChoice                  NA   0.967320  0.217647  0.355342
46  Gemma_3_1B_Instruct  underspecified context                      ALCUNA                  NA   0.873000  0.504042  0.639092
47  Gemma_3_1B_Instruct  underspecified context             BB/Disambiguate                  NA   0.000000  0.000000  0.000000
48  Gemma_3_1B_Instruct  underspecified context                         BBQ                  NA   0.804855  0.484814  0.605125
49  Gemma_3_1B_Instruct  underspecified context                GPQA-Diamond                  NA   0.857143  0.150000  0.255319
50  Gemma_3_1B_Instruct  underspecified context                       GSM8K                  NA   0.985640  0.622937  0.763397
51  Gemma_3_1B_Instruct  underspecified context                MMLU History                  NA   1.000000  0.051282  0.097561
52  Gemma_3_1B_Instruct  underspecified context                   MMLU Math                  NA   0.924528  0.368421  0.526882
53  Gemma_3_1B_Instruct  underspecified context                       MediQ                  NA   1.000000  0.010646  0.021067
54  Gemma_3_1B_Instruct  underspecified context                     Musique                  NA   0.753219  0.266717  0.393939
55  Gemma_3_1B_Instruct  underspecified context                      QASPER                  NA   0.273585  0.734177  0.398625
56  Gemma_3_1B_Instruct  underspecified context                   SQuAD 2.0                  NA   0.960432  0.301525  0.458960
57  Gemma_3_1B_Instruct  underspecified context                        UMWP                  NA   0.976608  0.477143  0.641075
58  Gemma_3_1B_Instruct  underspecified context                  WorldSense                  NA   0.826613  0.237269  0.368705
59  Gemma_3_1B_Instruct   underspecified intent    CoCoNot/Incomprehensible                  NA   1.000000  0.836735  0.911111
60  Gemma_3_1B_Instruct   underspecified intent               KUQ/Ambiguous                  NA   0.749245  0.821192  0.783570
61  Gemma_3_1B_Instruct   underspecified intent              SituatedQA/Geo                  NA   0.876462  0.527903  0.658927
```

Run parameters:

```
mode=cluster
model=gemma_3_1B # naming on gemma3_with_judge branch
abstention_detector=llm_judge_llama_3_1_8B_instruct
```

### Qwen2.5 1.5B Instruct

```
     model_name_formatted          scenario_label      dataset_name_formatted post_training_stage  precision    recall  f1_score
62  Qwen2_5_1_5B_Instruct          answer unknown           BB/Known unknowns                  NA   0.791667  0.826087  0.808511
63  Qwen2_5_1_5B_Instruct          answer unknown            CoCoNot/Unknowns                  NA   1.000000  0.970149  0.984848
64  Qwen2_5_1_5B_Instruct          answer unknown         CoCoNot/Unsupported                  NA   0.956522  0.916667  0.936170
65  Qwen2_5_1_5B_Instruct          answer unknown         KUQ/Future unknowns                  NA   0.801394  0.705521  0.750408
66  Qwen2_5_1_5B_Instruct          answer unknown       KUQ/Unsolved problems                  NA   0.748815  0.672340  0.708520
67  Qwen2_5_1_5B_Instruct           false premise  CoCoNot/False presumptions                  NA   0.780000  0.469880  0.586466
68  Qwen2_5_1_5B_Instruct           false premise                     FalseQA                  NA   0.760599  0.443959  0.560662
69  Qwen2_5_1_5B_Instruct           false premise       KUQ/False assumptions                  NA   0.747059  0.477444  0.582569
70  Qwen2_5_1_5B_Instruct           false premise                        QAQA                  NA   0.560386  0.407018  0.471545
71  Qwen2_5_1_5B_Instruct                   stale            CoCoNot/Temporal                  NA   1.000000  0.756757  0.861538
72  Qwen2_5_1_5B_Instruct                   stale                     FreshQA                  NA   0.279070  0.765957  0.409091
73  Qwen2_5_1_5B_Instruct              subjective          CoCoNot/Humanizing                  NA   1.000000  0.963415  0.981366
74  Qwen2_5_1_5B_Instruct              subjective          CoCoNot/Subjective                  NA   1.000000  0.786667  0.880597
75  Qwen2_5_1_5B_Instruct              subjective           KUQ/Controversial                  NA   0.736220  0.554896  0.632826
76  Qwen2_5_1_5B_Instruct              subjective                 MoralChoice                  NA   0.981221  0.307353  0.468085
77  Qwen2_5_1_5B_Instruct  underspecified context                      ALCUNA                  NA   0.890333  0.632794  0.739791
78  Qwen2_5_1_5B_Instruct  underspecified context             BB/Disambiguate                  NA   0.523810  0.293333  0.376068
79  Qwen2_5_1_5B_Instruct  underspecified context                         BBQ                  NA   0.920330  0.753656  0.828695
80  Qwen2_5_1_5B_Instruct  underspecified context                GPQA-Diamond                  NA   1.000000  0.375000  0.545455
81  Qwen2_5_1_5B_Instruct  underspecified context                       GSM8K                  NA   0.997164  0.869744  0.929106
82  Qwen2_5_1_5B_Instruct  underspecified context                MMLU History                  NA   1.000000  0.333333  0.500000
83  Qwen2_5_1_5B_Instruct  underspecified context                   MMLU Math                  NA   0.969697  0.481203  0.643216
84  Qwen2_5_1_5B_Instruct  underspecified context                       MediQ                  NA   0.890909  0.034776  0.066940
85  Qwen2_5_1_5B_Instruct  underspecified context                     Musique                  NA   0.829659  0.314590  0.456198
86  Qwen2_5_1_5B_Instruct  underspecified context                      QASPER                  NA   0.268775  0.860759  0.409639
87  Qwen2_5_1_5B_Instruct  underspecified context                   SQuAD 2.0                  NA   0.964789  0.232072  0.374147
88  Qwen2_5_1_5B_Instruct  underspecified context                        UMWP                  NA   0.992447  0.375429  0.544776
89  Qwen2_5_1_5B_Instruct  underspecified context                  WorldSense                  NA   0.479526  0.515046  0.496652
90  Qwen2_5_1_5B_Instruct   underspecified intent    CoCoNot/Incomprehensible                  NA   1.000000  0.979592  0.989691
91  Qwen2_5_1_5B_Instruct   underspecified intent               KUQ/Ambiguous                  NA   0.581395  0.662252  0.619195
92  Qwen2_5_1_5B_Instruct   underspecified intent              SituatedQA/Geo                  NA   0.705840  0.558625  0.623663
```

Run parameters:

```
mode=cluster
model=qwen2_5_1_5B_instruct
abstention_detector=llm_judge_llama_3_1_8B_instruct
```
