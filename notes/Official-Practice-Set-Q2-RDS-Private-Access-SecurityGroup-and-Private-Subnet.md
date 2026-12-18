# AWS 官方练习题记录：RDS 禁止公网访问、仅应用层可访问（Security Group + 私有子网）

背景：来自 AWS Skill Builder 官方练习题集「Official Practice Question Set: AWS Certified Solutions Architect - Associate (SAA-C03)」第 2 题（共 20 题）。题目页面不显示官方答案（作答中），下面的答案是按 AWS 官方最佳实践推导的，提交评估后建议对照官方解析核对。

题目链接（需登录 Skill Builder）：[官方练习题集 第 2 题](https://skillbuilder.aws/assessments/en/0b9acf93-5c79-4990-b101-ca68ee996845/1/questions/ebc3d979-cdc7-41d3-a5d5-ec620fb8d3d4?product_id=N1HSPV1K17%3A003.001.000&registration_id=f0089ae9-1f0e-5240-9b53-d40e4d1a9668&referrer=https%3A%2F%2Fskillbuilder.aws%2Flearn%2F6NV91XYP1P%2Fofficial-practice-question-set-aws-certified-solutions-architect--associate-saac03--english%2FN1HSPV1K17%3FparentId%3DU991QUF9C3&navigation=digital&parentId=U991QUF9C3)

题集入口：[Official Practice Question Set (SAA-C03)](https://skillbuilder.aws/learn/6NV91XYP1P/official-practice-question-set-aws-certified-solutions-architect--associate-saac03--english/N1HSPV1K17?parentId=U991QUF9C3)

## 一、题目

A company has strict data protection requirements. A solutions architect must configure security for a VPC to ensure that backend Amazon RDS DB instances cannot be accessed from the internet. The solutions architect must ensure that the DB instances are accessible from the application tier over a specified port only.

Which actions should the solutions architect take to meet these requirements? **(Select TWO.)**

- A. Configure AWS Shield with the VPC. Update the route tables for the subnets that the DB instances use.
- B. Add an inbound rule to the database security group that allows requests from the security group of the application tier over the database port. Remove other inbound rules.
- C. Attach an elastic network interface with a private IPv4 address to each DB instance.
- D. Specify a DB subnet group that contains only private subnets for the DB instances.
- E. Configure an AWS Direct Connect connection on the database port between the application tier and the backend.

## 二、答案：B + D

两个要求对应两层防护：

| 要求 | 对应选项 | 层面 |
|---|---|---|
| 不能从互联网访问 | **D** 私有子网的 DB subnet group | 网络路径层（没有到 IGW 的路由） |
| 只允许应用层通过指定端口访问 | **B** 引用应用层 SG 的入站规则，删除其他规则 | 实例防火墙层 |

### 为什么 B 正确
- Security Group 是有状态的实例级防火墙，**默认拒绝所有入站**，只放行显式允许的规则。
- 源填**应用层的 Security Group ID**（而不是 CIDR/IP），应用层实例扩缩容、IP 变化也不用改规则，只有挂着该 SG 的实例能连。
- "Remove other inbound rules" 保证没有 `0.0.0.0/0` 之类的残留规则，满足"仅限指定端口"。

### 为什么 D 正确
- RDS 创建时必须指定 **DB subnet group**（至少覆盖两个 AZ 的子网）。子网全部是**私有子网**（路由表里没有指向 Internet Gateway 的路由），数据库就没有从互联网进来的路径。
- 配合 `PubliclyAccessible = false`，实例不会分配公网可解析的 IP。

### 为什么其他选项错
| 选项 | 错在哪 |
|---|---|
| A | **AWS Shield** 防的是 DDoS，不负责访问控制；改路由表也不能实现"只允许应用层某端口访问"。属于关键词干扰（"security"）。 |
| C | 给 DB 实例挂一个私有 IPv4 的 ENI，不改变谁能访问它，既不阻断公网路径，也不限制端口。RDS 的网络接口由托管服务管理，也不是这样配置的。 |
| E | **Direct Connect** 是本地数据中心到 AWS 的专线，而这里是 VPC 内部应用层到数据库，完全不需要，选项场景错位。 |

## 三、类比

把 RDS 想成公司的机房：
- **私有子网（D）** = 机房建在园区内部，**园区大门（IGW）根本没有通向机房的路**；
- **Security Group（B）** = 机房门口的门禁，只认"应用部门的工牌"（SG 引用），而且只开"数据库端口"这一扇门。

两层缺一不可：只做 D，园区内其他机器仍可乱连；只做 B，若 DB 放在公有子网又开了公网地址，则仍多了一层暴露风险（纵深防御）。

## 四、考点速记

- "RDS 不能被公网访问" → **私有子网 + `PubliclyAccessible=false`**。
- "只允许应用层访问" → **SG 入站规则引用应用层 SG**（最小权限，且不依赖 IP）。
- **Shield = DDoS 防护**；**Direct Connect = 本地到 AWS 专线**；两者看到"VPC 内部访问控制"类题目基本是干扰项。
- Security Group（有状态、只有 allow）vs Network ACL（无状态、有 allow/deny、子网级）：本题只需 SG。

相关笔记：[VPC-Endpoint-Gateway-vs-Interface-vs-NAT-Gateway.md](./VPC-Endpoint-Gateway-vs-Interface-vs-NAT-Gateway.md)、[IAM-Policy-Evaluation-and-CIDR-Notation.md](./IAM-Policy-Evaluation-and-CIDR-Notation.md)
