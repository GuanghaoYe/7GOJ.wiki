subtask使用json配置

有四个字段，分别是case代表当前subtask编号，sub_case代表当前subtask测试点数量，score代表当前subtask分数,data里面是一一对于的sub_case个点，代表每个点在数据里面的编号

比如说

subtask 1 数据前5个点 30分

subtask 2 数据后5个点 70分的写法如下

[{"case": 1, "sub_case": 5, "score": 30, "data": {"1": 1, "2": 2, "3": 3, "4": 4, "5": 5}}, {"case": 2, "sub_case": 5, "score": 70, "data": {"5": 5, "6": 6, "7": 7, "8": 8, "9": 9, "10": 10}}]