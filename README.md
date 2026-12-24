# Sec-Agg-box
提出 SecAggBox——一个在基于 GMP 实现的 Paillier 加性同态聚合工作负载上叠加 Linux seccomp-BPF 系统调用白名单的部署期加固原 型。我们在 2 vCPU、Ubuntu 22.04 的虚拟机上开展了 480 组基准实验，覆盖 1024/2048/4096 位密钥、4-32 客户端、0%-50% 掉线率。结果表明：白名单策略在 480 次 运行中均正确完成密文聚合，同时通过 SIGSYS 终止对 socket、fork、clone、execve、 ptrace 等危险系统调用的调用；端到端 seccomp 开销在 4096 位密钥下仅为 +3.9%。客户 端掉线由子集聚合自然处理，无需任何掩码恢复协议。
