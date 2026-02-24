To automate MS SQL Server **stored-procedure performance metric collection**, you can use several built-in tools and features. Here’s how you can do it, step-by-step, including script samples and recommendations for reporting:

---

## 1. **Approach**

### (A) Use **SQL Server Query Store**  
- Captures execution statistics for procedures automatically
- Stores data over time (no need for manual logging)

### (B) Use **SET STATISTICS TIME, IO**
- Can run test scripts and capture actual resource usage in SQL output or log

### (C) Use **Dynamic Management Views (DMVs)**
- Query sys.dm_exec_query_stats, sys.dm_exec_procedure_stats for historical and real-time metrics

---

## 2. **Sample Scripts**

### **1. Enable Query Store (if not enabled)**
```sql name=enable_query_store.sql
ALTER DATABASE [YourDatabaseName] SET QUERY_STORE = ON;
ALTER DATABASE [YourDatabaseName] SET QUERY_STORE (OPERATION_MODE = READ_WRITE);
```

### **2. Collect Procedure Metrics with DMVs**
```sql name=collect_procedure_metrics.sql
-- Replace s_login_lms with your procedure name
SELECT
    OBJECT_NAME(qs.object_id, qs.database_id) AS proc_name,
    qs.execution_count,
    qs.total_elapsed_time / qs.execution_count AS avg_elapsed_time_ms,
    qs.total_worker_time / qs.execution_count AS avg_cpu_time_ms,
    qs.total_logical_reads / qs.execution_count AS avg_logical_reads,
    qs.total_physical_reads / qs.execution_count AS avg_physical_reads,
    qs.last_execution_time
FROM sys.dm_exec_procedure_stats qs
WHERE OBJECT_NAME(qs.object_id, qs.database_id) = 's_login_lms';
```
- Run once “before,” and again “after” with same test conditions.

### **3. Use STATISTICS TIME & IO in Query Script**
```sql name=procedure_test_stats.sql
SET STATISTICS TIME ON
SET STATISTICS IO ON

-- Example: Call your stored procedure N times
DECLARE @n INT = 100;
DECLARE @i INT = 1;

WHILE @i <= @n
BEGIN
    EXEC s_login_lms @YourParams;
    SET @i = @i + 1;
END

SET STATISTICS TIME OFF
SET STATISTICS IO OFF
```
- Output will show total CPU time, I/O, etc. Save to a file for analysis.

### **4. Query Store Metrics for a Procedure**
```sql name=query_store_metrics.sql
SELECT
    qs.[query_id],
    qt.[query_text],
    rs.[avg_duration] / 1000 AS avg_duration_ms,
    rs.[avg_cpu_time] / 1000 AS avg_cpu_time_ms,
    rs.[avg_logical_io_reads],
    rs.[avg_physical_io_reads],
    rs.[count_executions]
FROM sys.query_store_query qs
JOIN sys.query_store_query_text qt ON qs.query_text_id = qt.query_text_id
JOIN sys.query_store_runtime_stats rs ON qs.query_id = rs.query_id
WHERE qt.query_text LIKE '%s_login_lms%'
ORDER BY rs.avg_duration DESC;
```
- Can be scheduled using SQL Agent or run after each deployment.

---

## 3. **Automated Collection and Export**

- **(Option 1) SQL Agent Jobs:** Run above metrics scripts on schedule and export to tables, files, or email.
- **(Option 2) PowerShell/SSMS Automation:** Use PowerShell to periodically run scripts and save results as CSV.

### **PowerShell Sample (Export DMV Data)**
```powershell name=export_sql_metrics.ps1
Invoke-Sqlcmd -Query "SELECT ... FROM sys.dm_exec_procedure_stats ..." -ServerInstance "YourSQLServer" -Database "YourDatabase" | Export-Csv -Path "C:\metrics\before_metrics.csv"
```

---

## 4. **Integrated Reporting**

- Store metric snapshots in a reporting table (e.g., `dbo.procedure_metrics`)
- Use SQL to compare `before` and `after` datasets

```sql name=save_metrics_snapshot.sql
INSERT INTO dbo.procedure_metrics
(proc_name, snapshot_date, execution_count, avg_elapsed_time_ms, avg_cpu_time_ms, ...)
SELECT ... FROM sys.dm_exec_procedure_stats WHERE ...
```

---

## 5. **Summary**

- Automate procedure calls with STATISTICS TIME/IO and DMVs
- Use Query Store for long-term/per-user metrics
- Export results to CSV or SQL tables
- Compare metrics before-and-after changes
- Schedule with SQL Agent or PowerShell for hands-free collection
- Use SSMS, Power BI, or Excel for final reporting

---

**Want a complete script bundle or detailed automation for your exact environment?**  
Let me know if you want:  
- a ready-to-run SQL Agent job  
- PowerShell end-to-end setup  
- a full SQL/SSMS test harness for your specific stored procedure and parameters