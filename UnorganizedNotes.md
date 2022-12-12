（没整理，也不一定对）
# MINIOB

TupleCellSpec 管理一个 expression 和它的 alias

Tuple 要求实现 cell_num、cell_at、find_cell、cell_spec_at

RowTuple 管理一个 TupleCellSpec 的数组 speces，还存储一个 Table ptr 以及 record ptr

ProjectTuple 管理一个 TupleCellSepc 的数组 speces，还存储一个 Tuple ptr

CompoundTuple 存储一个 Tuple ptr 的数组

TableScanOperator 无孩子 存储一个 table ptr，管理一个 row_tuple、record 以及 record_file_scanner obj

ProjectOperator 单孩子 管理一个 PeojectTuple obj

PredicateOperator 单孩子 存储一个 FilterStmt obj

JoinOperator 双孩子 管理一个 JoinedTuple obj，存一个 is_first 的标记

考虑缓存子算子的多行结果：

- JoinOperator，把右子算子的所有行缓存，要管理 Record 的数组（一行缓存）的数组（所有缓存），要调用 JoindedTuple 的 set right records
- OrderOperator，把子算子的所有行缓存

## Create & Drop Table

### Create Table

判断元数据 .table 文件是否存在，存在则返回表已存在

创建 .table 文件

初始化 table_meta_，并打开、序列化到文件中，关闭文件

通过单例 bpm 创建 data 文件

- 创建文件然后关闭
- 打开文件
- 初始化 page，其数据填充为 BPFileHeader，初始化 allocated_pages 和 page_count 为 1，设置 bitmap
- seek 到文件头，把 page 写入文件，关闭文件

初始化 record_handler

- 用全局单例 bpm 打开 data 文件
    - new DiskBP，用 dbp 打开文件
        - 打开文件
        - 分配一个 header_frame，加载 page 到里面
- new RecordFileHandler，然后 init data_buffer_pool_

存储 base_dir

### Create Index

初始化 IndexMeta

new B+树索引 调用 create 函数

遍历数据 插入索引

### Drop Table

用全局单例 bpm 关闭 data 文件

删除 data 文件

删除 meta 文件

## 内存管理

所有的算子都在一个函数中分配和释放，比如 do_select

Record 是由 TableScanOperator 管理的，算子树的各个叶子节点必然是 TableScanOperator，其管理了一个 Record obj，其他地方的 Record ptr 都指向这里

对于需要缓存子算子数据的算子，需要管理 CompoundRecord 的数组。因为缓存数据必然需要拷贝，否则调用子算子的 next 之后，当前行数据就被下一行数据覆盖了。由谁拷贝由谁管理，所以要在算子析构时处理。这类型的算子有：JoinedOperator、OrderOperator

GroupByStmt 的 GroupByUnit、OrderByStmt 的 OrderByUnit、FilterStmt 的 FilterUnit 都是由各 Stmt 管理的，Unit 中的 Expr 是由 Unit 自己管理的

### Try to create index scan operator

传入 filter stmt

遍历每个 filter unit

如果这个 filter unit 满足一边是 filed 一边是 value，就用 filed 拿到 table 然后在这个表里找是否有对应的索引，当判断条件不是 equal to 时，就一直尝试去找 equal to 条件

创建 IndexScanOperator 算子

**该逻辑只适用于单表**

## NULL

要想给 nullable 的字段类型加上一个 bit 位标识

sql 层从词语法解析到执行阶段 do_xxx，以 Value 数组来存

在执行阶段：

- insert：make_record、构造 Record、insert_record
- delete：DeleteOperator 从子算子迭代取 RowTuple，拿到 record、delete_record
- update：未实现
- select：算子树的最下层从表中取数据，要么是 TableScan，要么是 IndexScan

Table Meta（create table）

- AttrInfo，只存了 name、type、length
- table.create_table 初始化了 table_meta，填充 fields，设置 record_size

make_record：

- 把 filedmeta（从 table_meta） 和 value 取出来，做类型校验 → value 要支持 null 类型，fieldmeta 要标识 nullable
- 根据 table_meta 取 record_size，new 一个这么大的 char 数组 record
- 依次把 filedmeta 和 value 取出来，通过 filed 取得字段 length 和 offset，memcpy 到 record 中

给 record 加上一个 bitmap

从 page 中取出 record 后，是由 RowTuple 来操作它的

RowTuple 有一个 TupleCellSpec 的数组，管理一个 Expression 和字符串 alias

这个数组是通过 set_schema 传入 Table 和 FieldMeta 数组来填充的，里面的每个 Expression 都是 FiledExpr

注意，系统列 trx 必定不为 null

create_table： 改了 table_meta

insert：改了 make_record

RowTuple：改了 set_record 和 cell_at

影响：

AttrInfo FieldMeta 都有 nullable 标记

拿到的 TupleCell 可能是 NULLS 类型

存的时候需要判断 nullable

取的时候不需要

NULLS 类型的 Value 的 data 为 nullptr

## group by

- select 子句中投影列 如果不是 group by 字段，那必须用聚合函数
- having 字句约束同上

构造算子

成员：

- FiledExpr 数组：Group By 子句指定的字段
- previous TupleCell 数组：前一行的 Group By 字段的值（或者直接存 Record？）
- return TupleCell 数组：当前组内聚合运算的结果（或者直接存 Record？）

在算子树中的位置：

- 下面要挂 sort 算子
- 出现在 sort 算子下层
- 出现在 table scan、index scan、join、where（predicate ）算子上层

next：

- 第一次调用的时候先取一行，然后初始化前值数组
- 循环调用子算子（sort）的 next 取出一行
- 通过 current tuple 和存储的前值，在 group by 字段的比较确定是否为同一组
- 如果为同一组，完成聚合运算
- 如果不是同一组，把聚合运算的结果填充到 current tuple 相应的位置上，返回给上层，修改前值数组

构造算子：

- 首先完成 TableScan、IndexScanOp、PredicateOp
- 提取 GroupBy FieldExpr，构造 Sort Operator
- 提取 SelectStmt 的 projects 中的 AggrFuncExpr，并在 projects 中替换为 FieldExpr
- 提取 SelectStmt 的 havings 中的 AggrFuncExpr，并在 havings 中替换为 FieldExpr  ？？？（考虑把 predicate 放在 groupby 算子内部）
- 用提取出来的 AggrFuncExpr 构造 GroupBy Operator
- 把 Sort Operator 挂在 GroupBy Operator 下面
- 把 GroupBy Operator 挂在 Having Predicate Operator 下面 （TODO）
- 接着处理 SortOp（order by）、ProjectOp

TODO：

- 算子内部需要处理 没有 groupby 只有 aggrfunc 的情况

ProjectTuple 通过 cell_at 拿数据，cell_at 中通过 spec 的表达式获取值，把 tuple_ 传下去，取出一个 TupleCell

对于 FiledExpr，其 get_value 调用了 tuple 的 find_cell

所以，要整一个 GroupByTuple，其 find_cell 首先要从内部 tuple_ 中找到 cell，然后根据聚合函数类型修改 cell 的类型，其 cell_at 可以设置为私有，也可以调用内部 tuple_ 的 cell_at，不考虑聚合函数

AggrFuncExpr：

get_value 会从参数 tuple 中找 field

Having Clause：

要把查询的内容推给 groupby op，可以去重

放在 groupby op 里面？

构造成一堆 condition 放在 selects 里面

GroupTuple:

成员变量：

- 聚集函数表达式 AggrFuncExpr 的数组
- 各表达式的结果 TupleCell 的数组
- count 用于计数 一个 group 内的行数
- 基础 tuple（其实就是下层算子的 current tuple），用于取原始数据

成员函数：

- init
- do_aggregate_start：用 group 的第一行数据设置运算结果、count
- do_aggregate：执行聚合运算
- do_aggregate_done：设置最终s运算结果，比如设置 count 的结果、把 sum 的结果除以 count 等
- find_cell：如果要找的字段在 aggr exprs 中， 就把对应位置的 aggr result（一个 TupleCell ）返回；如果不在，则从基础 tuple 中 find cell

Q：看逻辑是否适用于无 group by 字段但有聚合函数时的情况

## Trx

Operation:

- 类型可以是 增、删、改，还有未定义
- 每一个 Operation 会记录操作类型，以及 rid 信息（page num、slot num）
- 只要 rid 相同，operation 就相同

每个 record 都有一列系统字段 __trx 是 int32 类型，最高位是删除标记位，剩余位是事务ID，事务ID为 0 表示这条数据已经提交

- set_record_trx_id: 把 record 的系统字段 __trx 设置为事务内的 trx_id，如果当前操作是删除的话，给 trx_id 加一个删除位标记
- init_trx_info: 调用⬆️
- start_if_not_started: 如果事务 ID 是 0，原子自增事务ID
- is_visible: 判断某条 record 对当前事务是否可见。如果已提交或者被当前事务所操作，则根据是否删除确定是否可见；否则在被其他事务操作，如果有删除标记则可见，否则（说明是插入）不可见
- commit_insert: 设置 record 的事务ID为 0
- rollback_delete: 同⬆️
- commit: 拿到当前事务中针对每个表做的操作集合，调用 table 的提交操作完成提交，清空 operation，重置事务 ID 为 0
- rollback：同⬆️
- delete/insert_operation: 往 table 的 uset 中删/插（如果已由对 rid 的操作则插不进去） operation
- find_operation: 找到对 rid 的 operation 并返回
- insert_record:
    - 首先尝试在当前事务中找到对该 rid 的操作（应该找不到，新插入的 record 总是新的 rid）
    - 找到的话，如果是 delete 操作，则删除该 operation 暂时不返回，否则返回 error
    - 记录该 insert operation
- delete_record:
    - 没开启事务的话开启事务
    - 首先尝试在当前事务中找到对该 rid 的操作
    - 找到的话，如果是 insert 操作，则删除该 operation 返回成功，否则返回 error
    - 没找到则，设置 record 的系统字段（事务 ID 和删除标记），记录该 operation

在一个事务内对一条 record（以某表的 rid 标识）：

- 已有一条 insert
    - insert 后的 insert，报错
    - insert 后的 update 都应该记录为 insert，即**应该保持 insert 不变**
    - insert 后的 delete，删除 insert operation 即可，不需要记录 delete operation
- 已有一条 delete
    - delete 后的 insert，应该不会是同一个 rid
    - delete 后的 update，**应该报错**
    - delete 后的 delete， 报错
- 已有一条 update
    - update 后的 insert，报错
    - update 后的 update，**应该保持 update 不变**
    - update 后的 delete，**不应该返回 error，应该删除 update，记录 delete**

所以，update_record 的逻辑应该如下：

- 没开启事务的话开启事务
- 首先尝试在当前事务中找到对该 rid 的操作
- 找到的话，如果是 insert/update 操作，则保持不变，返回成功；否则返回 error
- 没找到则设置 record 的系统字段（事务 ID 和删除标记），记录该 update operation

Table 的 commit:

- delete: 根据 rid 取出 record，删除索引 entry，删除 record
- insert: 根据 rid 取出 record，调用事务的 commit insert，设置 record 的事务 ID 为 0，删除标记为 0
- **update: 根据 rid 取出 record，调用事务的 commit insert**

Table 的 rollback:

- delete: 根据 rid 取出 record，调用事务的 rollback delete，设置 record 的事务 ID 为 0，删除标记为 0
- insert: 根据 rid 取出 record，删除索引 entry，删除 record
- **update**: 根据 rid 取出 record，？？？？？？？？？？？？？

Table

- insert_record:
    - 调用事务的 init_trx_info（设置事务 ID 和删除标记）
    - 往 bufferpool 中插入 record
    - 调用事务的 insert_record，执行失败的话就从 buffepool 中删除 record 并返回错误
    - 维护索引，失败的话要删索引、删 record、调用事务的 delete_record
    - 增加 insert 类型的 redo log
- update_record:
    - 把多条更新包装在一个事务内部，最后生成多条 redo log？
- delete_record:
    - 维护索引
    - 删除 record
    - 调用事务的 delete record，增加 delete 类型的 redo log

CLogRecord: 

- 不管什么类型都有 header：lsn、trx_id_、type、logrec_len
- insert 类型：table name、rid、data len、data
- delete 类型：table name、rid
- MTR 类型：begin 和 commit

Redo 日志，update 类型的日志应该和 insert 类型类似

## 子查询：

### 约束：

- 子查询只会出现在 where 子句中
- [not] exists 谓词的结果取决于第一次调用 next 返回的是不是 RECORD EOF
- [not] in 投影列只有一列，可以有多行结果 （check when resolve）
- 其他 predicate，要求投影列只能有一列，结果只能有一行 （check when resolve）
- 考虑类型转换？

### 注意：

- 对于 not in 子查询来说，如果子查询返回的结果中有一个 NULL 类型的 cell，那么返回 false（tranlate not in a,b to ≠ a and ≠ b）
- and 和 or 同时出现，and 的优先级高于 or，要归属于表达式，构造成树的形式

### 父子查询的连接：

- 父查询执行到 PredicateOp 算子的 do_predicate 函数时，会取左右表达式，分别调用 get_value 函数，传一个 tuple 下去，拿一个 cell 回来。这个表达式有可能是一个子查询
    - exists 子表达式谓词可以通过拿到的是否为 undefined cell 来判断结果
    - in 子表达式谓词需要循环调用 get_value 直到返回一个 undefined cell，然后执行谓词 （**给 tuplecell 拓展 [not] in cells 方法**）
- 考虑父子查询会有关联的情况，需要把父查询的 tuple 也传下去。sub query expr 的 get_value 拿到父 tuple 后需要递归算子树，把父 tuple 设置到每一个 operator 内部，从而为某些 operator 的 expression （特别是 predicate op 的表达式）在 get_value 的时候提供父 tuple 的信息（构造一个 compund tuple 丢给 get_value）