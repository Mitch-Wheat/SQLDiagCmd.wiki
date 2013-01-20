SQLDiagCmd is a no install required, standalone executable command-line runner for Glenn Berry's SQL Server diagnostic scripts.

It will run a specified TSQL diagnostic script file and save the results to Excel, without requiring that Excel (or Office) be installed.


## How to Use

Download Glenn’s diagnostic script that targets your version of SQL Server and download (or build from this solution) `SQLDiagCmd.exe` 

Assuming they are in the same directory: 

    SQLDiagCmd.exe -E -S servername -i ".\SQL Server 2008 Diagnostic Information Queries.sql" -o  c:\temp -d "DB1;DB2" -A

The command options are:

    -S, --servername           Required. Server name or instance to run queries against.
    -E                         Use a trusted connection (Windows Authentication).
    -U, --username             Username for SQL Login.
    -P, --password             Password for SQL Login.
    -i, --inputfile            Required. Query diagnostic file to run.
    -o, --outputfolder         Required. Folder location to write results file.
                               Filename is made up of current time and servername.
    -A, --autofit              Auto-fit Excel columns. 
    -t, --timeout              Query timeout in seconds. Defaults to 360 seconds 
                               (for longer running queries).
    -d, --databases            Semicolon separated list of specific databases to
                               examine. Separate each database with a semicolon. 
                               Do not include spaces between databases and semicolon. 
    --help                     Display this help screen
 

This project uses [EPPlus](http://epplus.codeplex.com/) and the [Command Line Parser Library](http://commandline.codeplex.com/). 