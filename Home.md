https://www.zhihu.com/question/533056547/answer/2612395074

基本思路是：分割地面点，用当前帧的地面信息和local map的地面信息构建地面约束，把地面约束加权后添加到前端联合优化中，矫正roll & pitch 角的误差。整个工作是基于 Cartographer(3D) 做的，local map的维护部分使用了[增量式ikd-Tree](https://zhuanlan.zhihu.com/p/529926254)，实测由维护local map和计算[地面约束]引起的额外耗时只增加了5ms左右，基本不影响算法效率。