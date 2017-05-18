# TF-IDF（Term Frequency - Inverse Document Frequency）

TF式子中n_(i,j)是指，詞(Term)在檔案d_j中出現的次數，而分母則是在檔案中所有字詞(Term)的出現次數之總和。

Ex: 例如某一篇文件中，被我們篩選出兩個重要名詞，分別為「Alex」、「Den」，「Alex」在該篇文件中出現13次，「Den」出現87次，那「Alex」的 TF = 13 / ( 87 + 13 ) = 0.13，而「Den」的  TF = 87 / ( 87 + 13 ) = 0.87。
