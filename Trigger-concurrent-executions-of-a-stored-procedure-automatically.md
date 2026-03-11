If you want to trigger concurrent executions of a stored procedure automatically (rather than manually launching in SSMS windows), you can use **T-SQL** scripting, **SQLCMD batch**, or a simple PowerShell loop.

Below are a few methods:

---

### **Method 1: SQL Server Agent Job (Not truly simultaneous, but setup multiple jobs)**

If you have SQL Server Agent:

1. Create a job with a step to run your stored procedure:  
   ```sql
   EXEC YourStoredProcedureName;
   ```
2. Copy the job multiple times.
3. Start them all at once.

---

### **Method 2: SQLCMD Batch Script (Windows)**

Use a batch file to run multiple sessions with SQLCMD:

```bat
REM Save this as run_multi.bat

start sqlcmd -S <server> -d <database> -Q "EXEC YourStoredProcedureName"
start sqlcmd -S <server> -d <database> -Q "EXEC YourStoredProcedureName"
start sqlcmd -S <server> -d <database> -Q "EXEC YourStoredProcedureName"
start sqlcmd -S <server> -d <database> -Q "EXEC YourStoredProcedureName"
start sqlcmd -S <server> -d <database> -Q "EXEC YourStoredProcedureName"
```
- Update `<server>`, `<database>`, and procedure name.
- Run the batch file and it will launch several concurrent processes.

---

### **Method 3: PowerShell (Parallel Sessions)**

```powershell
# Launch 10 simultaneous executions of the stored procedure

$server = "localhost"
$database = "YourDatabase"
$procedure = "YourStoredProcedureName"
for ($i = 1; $i -le 10; $i++) {
    Start-Process sqlcmd -ArgumentList "-S $server -d $database -Q `"EXEC $procedure`""
}
```

---

### **Method 4: T-SQL Loop (Serial, but can use WAITFOR for overlap)**

```sql
-- Runs the stored procedure multiple times in the same session
DECLARE @i INT = 1;
WHILE @i <= 10
BEGIN
    EXEC YourStoredProcedureName;
    SET @i = @i + 1;
END
```
> *Note*: This produces sequential execution. True concurrency requires multiple sessions.

---

### **Method 5: Python Example (“subprocess” for SQLCMD)**

```python
import subprocess

server = "localhost"
database = "YourDatabase"
procedure = "YourStoredProcedureName"

for _ in range(10):
    subprocess.Popen([
        "sqlcmd", "-S", server, "-d", database, "-Q", f"EXEC {procedure}"
    ])
```

---

## **Summary Table**

| Method           | True Parallel?      | How To Use                                 |
|------------------|--------------------|--------------------------------------------|
| Multiple SSMS    | Yes (manual)       | Open several windows, run script in each   |
| SQLCMD Batch     | Yes                | Create/run batch file                      |
| PowerShell       | Yes                | Run PowerShell script                      |
| T-SQL Loop       | No (serial)        | In one session, use loop                   |
| Python Script    | Yes                | Run Python with subprocess                 |

---

### **Recommended for Most Users:**
Use the **SQLCMD batch file** or **PowerShell script** for fast parallel testing.

Let me know which method you prefer and I can tailor the script further (e.g., add login details, parameters)!