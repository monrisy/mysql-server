# MySQL触发器实现层次与binlog行为分析

## 1. 触发器是在SQL层实现的

是的，MySQL的触发器**完全在SQL层实现**。从源代码可以看到，触发器相关的核心文件都位于 `sql/` 目录下：

### 核心文件结构

| 文件 | 功能 |
|------|------|
| `sql/trigger.h/cc` | Trigger类定义，触发器的创建、解析和执行 |
| `sql/sql_trigger.h/cc` | CREATE/DROP TRIGGER语句的执行逻辑 |
| `sql/table_trigger_dispatcher.h/cc` | 表触发器调度器，管理表上的所有触发器 |
| `sql/trigger_chain.h/cc` | 触发器链，同一事件可以有多个触发器 |
| `sql/sp_head.cc` | 存储过程头，触发器通过sp_head执行 |

### 触发器执行流程

```
DML语句 (INSERT/UPDATE/DELETE)
        ↓
SQL层处理 (sql_insert.cc / sql_update.cc / sql_delete.cc)
        ↓
Table_trigger_dispatcher::process_triggers()
        ↓
Trigger_chain::execute_triggers()
        ↓
Trigger::execute()
        ↓
sp_head::execute_trigger()  // 触发器本质是一个存储过程
```

## 2. binlog中的触发器记录

### 2.1 CREATE TRIGGER语句

当执行 `CREATE TRIGGER` 语句时，**该DDL语句本身会被记录到binlog中**：

```cpp
// sql/sql_trigger.cc 第331-334行
DEBUG_SYNC(thd, "trigger_ddl_stmt_before_write_to_binlog");
return write_bin_log(thd, true, stmt_query.ptr(), stmt_query.length(),
                     trg_created_or_dropped);
```

这个binlog事件会复制到slave，slave会创建相同的触发器。

### 2.2 触发器触发时的binlog行为

**关键问题：触发器触发时是否会再执行一条功能和触发器相同的SQL，导致同一次变更出现两次？**

**答案：不会！** MySQL有两种binlog格式，行为不同但都不会导致重复：

#### Statement-based binlog (语句格式)

- binlog只记录**原始的DML语句**（如 `INSERT INTO t1 VALUES (1)`）
- **不会**单独记录触发器执行的SQL语句
- 当slave重放这个DML语句时，触发器会**在slave上自动执行**
- 这意味着master和slave都只执行一次触发器

```
Master:                              Slave:
INSERT INTO t1 VALUES (1)            (从binlog读取INSERT语句)
    ↓                                     ↓
触发器自动执行                        执行INSERT语句
    ↓                                     ↓
binlog只记录INSERT语句      -------→  触发器自动执行
```

#### Row-based binlog (行格式)

- binlog记录的是**最终的行变更数据**（包含触发器产生的效果）
- 触发器在master上执行后产生的所有行变更，都会以Row Event形式记录
- **slave不会执行触发器**，只是直接应用这些行变更
- 这样也不会导致重复

```
Master:                                      Slave:
INSERT INTO t1 VALUES (1)                    (从binlog读取Row Events)
    ↓                                             ↓
触发器执行，修改其他表                         直接应用行变更到t1
    ↓                                             ↓
binlog记录：                                  直接应用行变更到其他表
  - Write_rows_log_event (t1)   -------→      (触发器不执行!)
  - 触发器产生的变更(Row Events)
```

## 3. 源代码证据

### 3.1 触发器在SQL层执行

```cpp
// sql/trigger.cc 第388-419行
bool Trigger::execute(THD *thd) {
  if (has_parse_error()) return true;

  bool err_status;
  Sub_statement_state statement_state;
  Query_block *save_current_query_block;

  thd->reset_sub_statement_state(&statement_state, SUB_STMT_TRIGGER);
  
  // ... 省略部分代码 ...
  
  // 触发器通过存储过程引擎执行
  err_status = m_sp->execute_trigger(thd, m_db_name, m_subject_table_name,
                                     &m_subject_table_grant);
  
  thd->restore_sub_statement_state(&statement_state);
  return err_status;
}
```

### 3.2 触发器在DML处理中被调用

```cpp
// sql/sql_insert.cc 第2047-2050行 (INSERT操作中调用UPDATE触发器)
trg_error = (table->triggers &&
             table->triggers->process_triggers(thd, TRG_EVENT_UPDATE,
                                               TRG_ACTION_AFTER, true));
```

### 3.3 Row-based binlog中记录行变更

```cpp
// sql/handler.cc 第8203行
Log_func *log_func = Write_rows_log_event::binlog_row_logging_function;

// sql/handler.cc 第8232行  
Log_func *log_func = Update_rows_log_event::binlog_row_logging_function;

// sql/handler.cc 第8260行
Log_func *log_func = Delete_rows_log_event::binlog_row_logging_function;
```

## 4. 总结

| 问题 | 答案 |
|------|------|
| 触发器在哪层实现？ | **SQL层**，位于 `sql/` 目录下 |
| CREATE TRIGGER会记录到binlog吗？ | **是的**，作为DDL语句记录 |
| 触发器触发时会额外记录SQL吗？ | **不会** |
| 会导致同一次变更出现两次吗？ | **不会** |

### binlog格式对比

| binlog格式 | 记录内容 | slave行为 | 触发器执行 |
|------------|----------|-----------|-----------|
| Statement-based | 原始DML语句 | 重放SQL语句 | slave上执行触发器 |
| Row-based | 行变更数据 | 直接应用行变更 | slave**不**执行触发器 |

**结论**：无论使用哪种binlog格式，MySQL都保证了数据一致性，不会因为触发器导致同一变更被执行两次。
