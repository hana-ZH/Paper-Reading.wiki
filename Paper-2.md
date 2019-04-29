**CrowdDefense: A Trust Vector based Threat Defense Model in Crowdsourcing Environments**
# 概要
众包平台的参与者主要分为请求者和工人两种角色，其中请求者负责发布任务，工人负责完成任务。在众包平台中存在一类垃圾工人，他们为了获取奖励或破坏众包流程，会对诚实请求者发布的任务提交大量随机且错误的答案。例如，在百度问答中一些圾工人会在不同问题下提交相同答案，这些答案质量往往不高。这种行为无疑会降低其他用户的积极性，以至于平台失败。

为了抵御这些威胁，研究者们提出了**基于声誉的防御机制**和**基于验证的防御机制**。基于声誉的方法是根据工人以往的答题质量来计算一个声誉值，只有声誉值高的工人才被允许参与到接下来的任务中；而基于验证的方法是通过设置测试问题来检测工人是否诚实，只有诚实工人才被允许参与到接下来的任务中。这两种方法都能在一定程度上抵御上述攻击，但是基于声誉的方法不能检测出那些勾结同伙提高声誉的工人，而基于验证的方法在面对大量具有伪造的“良好”声誉的垃圾工人时，需要耗费大量时间进行验证。

因此，本文分析了三种垃圾工人勾结同伙的威胁模型，并提出了一种基于信任向量的防御方法--**CrowdDefense**。

# 三种威胁模型
作者首先构建了一个众包信任网络来帮助理解和分析三种威胁模型。
## 众包信任网络

***众包信任网络（Crowdsourcing Trust Network，CTN）：一个由请求者和工人构建的二分图。如果工人在请求者发布的任务下提交了答案，则该工人和请求者之间存在连接。***

下图是一个众包信任网络的例子：
![众包信任网络](https://github.com/hana-ZH/Paper-Reading/blob/master/paper2/CTN.png)

图中w代表工人，r代表请求者，请求者只能和工人相连，而不能请求者和请求者连接或者是工人和工人连接，图中请求者和工人之间的边上有权重--直接信任DT。

***直接信任（Direct Trust，DT）：表示直接相连的工人与请求者之间的信任关系，即请求者发布的所有任务中，工人的答案采纳率。***
例如，如果工人w1向请求者r3提交了5个答案，其中只有3个答案被r3所采纳，那么两者之间的DT值就是3/5。也就是说它代表的是w1相对与r3的一个答案采纳率。

总的来说众包信任网络就是由请求者和工人以及他们之间的直接信任关系所组成的网络。

A. Crowdsourcing Trust Network (CTN)
A worker links to a requester if the worker has submitted one or more answers in the HITs published by the requester. On each edge that links such a worker and a requester, we calculate the answer approval rate to reflect the Direct Trust (DT) between them.
如果工人在请求者发布的HITs下提交了答案，则该工人和请求者之间存在链接。DT（直接信任）表示一个工人和一个请求者之间的直接信任关系，它代表了工人提交给改请求者答案的接受率。（请求者不一定接收工人的答案）







CTN的例子：这是一个众包信任网络，w代表工人，r代表请求者，节点之间的边DT表示工人提交给请求者所有答案的采纳率。



















B. Three Types of Accomplices in a CTN
刚刚提到基于信誉的防御和基于验证的防御，在面对垃圾工人勾结同伙提升信誉的情况下不适用。那么众包平台上哪些用户可以称为垃圾工人的同伙呢？在CTN中有三种类型的同伙：Spam Requester、Grey Requester、Grey Worker。

1）Spam Requester: A spam requester is the one who only publishes shadow HITs to assist spam workers to obtain good reputations. 
shadow HITs指的是：预先把答案给垃圾工作者的众包任务
Spam Requester：只发布shadow任务帮助垃圾工人获得好声誉的请求者。

2）Grey Requester: A grey requester is the one who publishes both ordinary HITs and shadow HITs. In general HITs, a grey requester behaves as an honest requester. While, in shadow HITs, a grey requester boosts spam workers’s reputations. 
Grey Requester：既发布shadow任务又发布普通任务，在普通任务中表现为诚实请求者，在shadow任务中帮助垃圾工人提升声誉。

3）Grey Worker: A grey worker behaves as an honest worker in the HITs published by honest requesters, but colludes with spam requesters and grey requesters in shadow HITs.Consequently, an honest requester may connect to a spam worker via a grey worker.
Grey Worker：在诚实请求者发布的任务中表现为诚实工人，而在shadow任务中伙同垃圾请求者和灰色请求者提升垃圾工人的声誉。总的来说，一个城市请求者或许会通过一个灰色工人与垃圾工人间接链接。

C. Three Threat Patterns in Crowdsourcing
根据上面分析的三类同伙，本文提出了三种威胁模型。
1）Threat Pattern A (Collusion with Spam Requesters): A spam worker continuously transacts with spam re- questers in shadow HITs to maintain a good reputation. After it, the spam worker continuously submits random and erroneous answers in the HITs published by an honest requester. However, one characteristic of such a spam worker is that he/she cannot link to other honest requesters via any edge with a high DT value.
垃圾工人通过伙同垃圾请求者来提高声誉，然后垃圾工人可对诚实请求者发布的HIT提交重复且错误的答案。弱点：与直接连接的诚实请求者的DT值很小，垃圾工人和垃圾请求者形成了孤岛，容易被检测出来。
如图所示：红色标注的w5是垃圾工人，r5是垃圾请求者，w5通过伙同r5（w5事先知道答案/r5只采纳w5的答案）得到高DT值以提升声誉。与之相反，与r5直接连接的诚实工人w4因为提交的答案不被采纳，所以他的DT值很低。如果只考虑声誉的话，与w5直接连接的诚实请求者r2、r4将选择相信他并允许他提交答案。但是w5作为垃圾工人会提交大量重复且错误的答案，所以w5与r2、r4之间的DT值很小。如果w5参加了更多的shadow任务获得了高的采纳率，那么间接连接的诚实请求者r1和r3也会选择相信他并让他提交答案。 （连接：链路上的DT值都大于阈值。直接连接：两点之间的路径长度为1且DT大于阈值，如r4与w2。间接连接：两者之间的路径长度大于1且路径上的所有DT大于阈值，如r4与w1。）













2）Threat Pattern B (Collusion with Spam Requesters and Grey Requesters): A spam worker transacts with both spam requesters and grey requesters in shadow HITs to boost his/her reputation. As a grey requester directly links to some honest workers via edges with high DT values, it indirectly links spam workers with honest participants by approving the spam workers’ answers in shadow HITs. With the assistances of grey requesters, spam workers and spam requesters can avoid forming a small clique that can be easily detected.（帮助垃圾工人以较高DT间接连接诚实工人）
如图所示：垃圾工人w5余灰色请求者r4勾结，r4通过发布shadow任务提高w5的采纳率。因为r4直接与一些诚实工人以较高的DT值（如w2）相连，通过灰色请求者垃圾工人w5间接连接了其他诚实请求者r1、r2、r3。避免威胁模式A中垃圾工人和垃圾请求者形成了孤岛，容易被检测出来的问题。














3) Threat Pattern C (Collusion with Spam Requesters,Grey Requesters and Grey Workers): A spam worker firstly boosts his/her reputations by transacting with both spam requesters and grey requesters in shadow HITs. Moreover, grey workers collude with a spam worker, which can deeply conceal the spam worker. Such a spam worker indirectly links to other honest requesters via both grey requesters and grey workers, which makes itself be extremely hard to be discovered.（避免垃圾工人和同伙-垃圾请求者被发现）
垃圾工人通过伙同垃圾请求者和灰色请求者发布的shadow任务提高声誉。灰色工人伙同垃圾请求者，避免垃圾请求者发布只采纳垃圾工人答案的情况。如图所示：垃圾请求者r5不仅采纳垃圾工人w5、还采纳灰色工人w6，对应的DT都很高。避免通过发现垃圾请求者后找到垃圾工人的情况，进一步加大了发现垃圾工人的难度。















诚实工人通过大量含有高DT值边的信任路径间接连接到其他诚实用户，而垃圾工人可信路径的数目是一定的，并且路径上的DT值不稳定。因此，本文参考一个工人与一个请求者信任路径上的DT值来推断它们之间的信任关系。根据一个工人与不同请求者之间的信任关系，来判断该工人的可信度。

TRUST VECTOR-BASED THREAT DEFENSE
1）Trust Trace (TT) based Trust Inference 
In a CTN, each trust path linking a requester and a worker contains the trust information between the requester and the worker. We term the trust information as Trust Trace (TT).
在众包信任网络中，连接了一个请求者和一个工人的信任路径包含了它们之间的信任信息，我们将这个信任信息叫做信任跟踪（TT）。










从ri到wj有多条路径，如果路径上所有的DT值都大于阈值，则用第一个式子计算，否则用第二个式子计算。例如：从r1到w2的一条路径上所有DT值都大于阈值，那么TT采用第一个式子计算







TT（r1，w2）= （DT（r1，w1）+ DT（w1，r2）+ DT（r2，w2））/ 3





这条r1到w2的路径上存在DT小于阈值，采用第二个式子计算TT值：
TT（r1，w2）= -（DT（r1，w1）+ DT（w1，r2））/ 2

根据前面的例子我们可以知道，从r1到w2的路径不止一条，那么我们在刻画r1与w2的信任关系时需要综合考虑所有从r1到w2的路径，之前TT（r1，w2）计算的是从r1到w2的路径中的一条。Strength of Trust (SOT)信任强度就是用来表示w2对r1的可靠性的。

Worker Trust Vector (WTV)
将请求者分为三类：
1、认证请求者：被众包平台人工认证并标注为可信的请求者；
2、活跃请求者：未被平台验证，但在众包平台中拥有好声誉；
3、普通请求者：从发布过一定数量的HITs并拥有普通声誉的请求者中随机选取，并没有特别的特征。

确定信任(DeT)：工人与多名认证请求者的SOT均值
非确定信任（NDeT）：工人与多名活跃请求者的SOT均值
普通信任（OT）：工人与多名普通请求者的SOT均值
这三者组成了工人的信任向量WTV=（DeT，NDeT，OT）

As a spam worker can only increase its SOTs between himself/herself and accomplices, he/she cannot increase all the trust values in a WTV。
垃圾工作者不能提高所有请求着的SOT值，体现在WTV里就是这三部分不可能都高。













策略：计算所有工人的WTV向量，然后分别计算三个特征的均值，选择WTV值都高于均值的工人作为可信工人。

EXPERIMENTS
在真实数据集上模拟生成了垃圾工人和同伙
目标：选择可信的工人集合
与先进的三个方法进行对比：CrowdTrust（考虑HITs任务类型和回报）、H2010e（考虑工人的长短期信誉）、AMT（考虑答案的全局采纳率）
实验一：









诚实工人240人，垃圾工人60人。 4:1
随着同伙数量的增加，各个算法得到的工人集合中诚实工人和垃圾工人的比例

























蓝色部分是本文提出的算法，其他颜色是对比的算法。可以看到这三种算法挑选出来的工人集合中诚实工人和垃圾工人的比例接近4:1，这和模拟的数据集中的比例是一致的。说明这三种算法没有考虑到垃圾工人勾结同伙提高声誉的情况，无法抵御A、B、C三种攻击。而本文提出的算法在这方面效果很好，挑选的垃圾工人占比很小。

实验二：








随着垃圾工人数量的增加，看本文算法挑选诚实工人的有效性。















可以看出该算法比较稳定。

CONCLUSION
1、提出了三种威胁模型；
2、设计了一个新的工人信任向量（WTV）来评估工人的可信度；
3、基于该信任向量，提出了一种威胁防御模型——CrowdDefense。