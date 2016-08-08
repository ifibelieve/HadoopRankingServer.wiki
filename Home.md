**HadoopRankingServer**

Sum->Sort->Rank
1. Sum : (id : point) -> (sum(point) : list(id))
1. Sort : (sum(point) : list(id)) -> TotalOrderPartitioner -> (rank : id, sum(point) )

