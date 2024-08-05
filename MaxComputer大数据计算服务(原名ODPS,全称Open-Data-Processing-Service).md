MaxCompute提供了以下功能：数据通道、开发作业与分析作业
Project（项目空间）是MaxCompute的基本组织单元，它的概念相当于传统数据库中的Schema或者Database。
Table（表）是MaxCompute的数据存储单元，有着由行、列组成的二维逻辑结构。表包括内部表和外部表。
Partition（分区）空间是创建table时指定的一个或多个字段作为分区列，并且可以指定多级分区。
Views（视图）是建立在表之上的一个虚拟表，与传统数据库中的概念类似。
Instance（实例）表示实际运行作业（Job）的一个具体实例，是一个动态概念。
UDF（User Defined Function，即用户自定义函数）当内建函数不能满足需求时可自行创建UDF。
Resource（资源）是MaxCompute中的特有概念。例如将java类文件打包为jar文件上传MaxCompute后，就成为了其中的一个资源。
UDF便需要依赖这些资源。资源类型包括File类型、Table类型、Jar类型、Archive类型、Python类型，大小限制为512MB。
User（用户）、Role（角色）则是MaxCompute中与安全管理有关的概念。
Lifecycle生命周期表数据若在一段指定时间内没有变动，将被MaxCompute回收删除，但表结构不会删。

系统架构（分层）：
客户端> REST API, SDK, CLT, IDE
接入层> HTTP Server（云账号服务）
逻辑层(控制层)> SQL Planner, worker, scheduler, executor (核心层，MetaStore，提现了maxcomputer的控制体系)
存储/计算层> MR Job, SQL Job, Pangu, Fuxi

客户端与接入层的交互：
客户端请求命令时会自带有AccessID和SHA1签名信息。接入层先将请求通过一个LVS负载均衡，将命令分配到不同的http server上，而http server解析出的AccessID和SHA1信息会传到云账号服务器进行校验。验证通过后，云账号服务器会返回一个AccountID给HTTP server. 一个AccountID与多个AccessID对应，后续请求中，发送请求将使用AccountID而非AccessID。 下一步HTTP server将命令发送到MAXComputer逻辑层进行处理。

逻辑层功能：命令解析，项目空间管理(project增删改)，对象管理（table，resource，task），元数据管理，授权管理等
  Task(任务)：基本计算单元，比如一个SQL查询，一个MapReduce程序
  Job(作业)：task任务之间的执行顺序称为工作流（Workflow）,一个或者多个任务及其工作流就组成了Job（作业）
  Instance(实例)：Job被提交到MaxCompute系统中运行，系统就会为其生成一个实例，实例保存了作业执行时的快照（Snapshot）、返回状态等信息

工作组件：
  Worker(请求处理器)：相当于客服中心，一个请求进入接入层，worker就会处理。如果只是restful请求，或只是对用户空间，表，资源，任务等的管理类请求，worker本地就处理了。如果是涉及到计算型的作业（如SQL,MapReduce），worker就会交给schedule(调度器)
  schedule(调度器)：相当于中央控制室，当收到worker提交过来的作业，并产生instance后，schedule就负载instance的调度。
  Executor(作业执行器)：相当于一线工作人员，executor负责执行taskpool任务池里的任务task。executor先判断自身资源是否充足，充足则轮询taskpool取出task提交给计算层，并监控task运行状态汇报给schedule

存储/计算层：
即阿里云的飞天内核（自研的大型分布式计算系统）。
  盘古(pangu)：提供分布式文件系统服务，其聚集了大量普通机器的存储资源以提供大规模可靠的存储服务
  伏羲(fuxi)：系统提供资源管理和任务调度。

数据通道：
tunnel

计算模型：
MapReduce：用来把一组键值对映射成一组新的键值对
    hadoop生态中经典批处理计算模型，处理阶段：输入数据--Map(将输入变成键值对)--Shuffle(排序，分配reduce)--Reduce(全局聚合)--输出数据
SQL：类似hive SQL转换为MapReduce在hadoop上执行，这里是将SQL转成MapReduce在maxcompute执行
    SQL主要包括：from,join,where,group by,select,sum,distinct,count,order by. maxcompute采用的是列存储。
Spark：运行基于Yarn调度，maxcomputer设计了cupid平台，以原生支持yarn所支持的计算框架。
    yarn主要有3个接口：用于客户提交作业的YarnClient；用于app master向resource manager申请和释放资源的AMRMClient；用于启动和停止Container的NMClient. 集群中Cupid task将作业提交给Fuxi Master, fuxi master启动Cupid master(即resource manager)来根据yarn协议启动或释放yarn中的app master。fuxi agent会启动Cupid worker(即Node Manager)来根据yarn协议启动或释放contains。

  




