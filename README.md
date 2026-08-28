While working on drug repurposing pipelines, after network pharmacology, many targets become evident. But to know which target is pathologically relevant related to the gene expression in that particular cancer, an ML model was contructed to priortize the targets. The prioritized targets are then used in structural dynamics studies (Molecular Docking and MD simulations). The concept is unique and it saves a lot of time in initial drug repurposing processes. 
In biological hightroughput screening, supervised machine learning models are used. In the same way, clinical labels were assigned to each target on the basis of their FDA-approved therapies available in the market. The assigned labels were as following
AR and PARP ..... 3
TP53, KDR, EGFR, MDM2 .... 2 
KIT, MMP9, ALB .... 1
PGR .... 0 
Once the labels were assigned, then three base learners namely Random Forest, XGBoost, and SVM were used. These base learners gave their scoring 
But the final decision was made in accordance with a meta learner which took all the scores and gave a final, optimised score
For performance metrics, pearson's correlation, MAE, and MSE were found 
LeaveOneOut and Jackknife analyses were also done to find out the performance of the model 
