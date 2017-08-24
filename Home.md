
http://www.infoq.com/cn/articles/raft-paper
https://toutiao.io/posts/rjm5k7/preview
http://www.bijishequ.com/detail/256366?p=11-63



Client interaction
典型的用户交互流程：
1.       Client发送command给Leader
            若Leader未知，挑选任意节点，若该节点非Leader，则重定向至Leader
2.       Leader追加日志项，等待commit，更新本地状态机，最终响应Client
3.       若Client超时，则不断重试，直至收到响应为止
细心的读者可能已经发现这里存在漏洞：Leader在响应Client之前crash，如果Client简单重试，可能会导致command被执行多次。
Raft给出的方案：Client赋予每个command唯一标识，Leader在接收command之前首先检查本地log，若标识已存在，则直接响应。如此，只要Client没有crash，可以做到“Exactly Once”的语义保证。
个人建议：尽量保证操作的“幂等性”，简化系统设计！