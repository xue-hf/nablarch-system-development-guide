# 一般处理的实现方法（批处理）

## 以DB为输入的批处理

### 输入数据读取部分的实现方法

- 继承`BatchAction<SqlRow>`实现。
- reader使用DatabaseRecordReader。

按以下方式生成statement并设置到DatabaseRecordReader。
````java
    /**
     * {@inheritDoc}
     * 生成用于读取文件输出目标数据的{@link DatabaseRecordReader}。
     */
    @Override
    public DataReader<SqlRow> createReader(ExecutionContext ctx) {

        int count = countByStatementSql("GET_OUTPUT_FILE_DATA");
        writeLog("M000000001", count);

        DatabaseRecordReader reader = new DatabaseRecordReader();
        SqlPStatement statement = getSqlPStatement("GET_OUTPUT_FILE_DATA");
        reader.setStatement(statement);
        return reader;

    }
````

## 以文件为输入的批处理

### 输入数据读取部分的实现方法

- 读取器继承`DataReader<表单类>`实现。
- Action继承`BatchAction<表单类>`实现。
- 具体实现请参考nablarch解说书「[创建文件到DB的批处理](https://nablarch.github.io/docs/LATEST/doc/application_framework/application_framework/batch/nablarch_batch/getting_started/nablarch_batch/index.html)」。

## 输出文件的批处理
- 文件路径管理请使用[文件路径管理](https://nablarch.github.io/docs/LATEST/doc/application_framework/application_framework/libraries/file_path_management.html#file-path-management)功能。
- 文件输出请使用[数据绑定](https://nablarch.github.io/docs/LATEST/doc/application_framework/application_framework/libraries/data_io/data_bind.html)。
- 文件打开（ObjectMapper的生成）请在重写的BatchActionBase#initialize内进行。  
- 文件关闭（ObjectMapper的关闭）请在重写的BatchActionBase#terminate内进行。
