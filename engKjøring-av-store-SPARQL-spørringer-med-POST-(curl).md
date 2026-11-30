> For Norwegian, see [[Kjøring av store SPARQL-spørringer med POST (curl)]]

# Running large SPARQL queries with POST (curl)

– **How to avoid the error "Request Header Fields Too Large" (HTTP 431)**

If you run a very large query that is sent as HTTP GET (for example from the browser), you may in rare cases get the error message:  

```
HTTP 431 – Request Header Fields Too Large
```

This means two things:  
1. Your query has become so large that it exceeds the limit for an HTTP GET request. In our tests, 48,000 characters worked in Beta, while 70,000 characters gave this error. In Prod, 65,000 characters worked, while 67,500 characters gave the error, so it takes a lot. (In GraphDB, which we used before, the limit was only 2 KB.)  
2. This is typically not a query that should be run often in the production environment – it can be compared to driving an oversized load across both lanes of the motorway with escort vehicles: it takes up space and slows down other users.  

> ⚠️ **Note**  
> Large queries can put a heavy load on the production environment. Use this method only as an exception – for example to extract a larger dataset on a rare occasion (e.g. once a year), which you then process locally.  

To get around the GET limit, you must use **HTTP POST**. The easiest way is from the command line (Command Prompt or PowerShell in Windows, Terminal on Mac/Linux). The recipe below shows how to use Command Prompt (CMD) in Windows.

---

## Recipe: running a SPARQL query with curl (POST)

1. **Prepare the query file**  
   Save the query text in a file, e.g. `q1.txt`. Note where on your computer you saved it, e.g. `C:\Users\username\`.

2. **Open the command line**  
   Press the Windows key, type `cmd` and open Command Prompt.

3. **Navigate to the right folder**  
   Use `cd` to go to the folder where you saved `q1.txt`:  
   ```
   cd C:\Users\username
   ```

4. **Run curl with POST**  
   Paste the following command and press Enter:  
   ```
   curl.exe -X POST "https://sparql-data.udir.no/repositories/201906" ^
     -H "Accept: text/csv" ^
     -H "Content-Type: application/sparql-query" ^
     --data-binary "@q1.txt" -o resultater.csv
   ```
   - `-X POST` makes sure we use POST instead of GET.  
   - `--data-binary "@q1.txt"` sends the content of the file as the query.  
   - `-o resultater.csv` saves the results locally.  

5. **Choose the result format**  
   You can replace `"Accept: text/csv"` with other formats that Fuseki supports:  
   - `text/csv`  
   - `text/tab-separated-values` (TSV)  
   - `application/sparql-results+json`  
   - `application/sparql-results+xml`  

6. **See the status and the finished result**  
   Along the way you will see an overview of the amount of data sent and received. When the prompt (`C:\...>`) appears again, the file has been downloaded to the same folder you ran the command from.  

7. **Continue working locally**  
   You now have a result file you can open in the tool of your choice.  
   - For CSV: remember that Excel sometimes has problems with UTF-8. Use *Data → From Text/CSV* to import the file correctly. [[We have written a short piece about this here|engOverskriftsrader-og-utf-8-ved-import-av-SCV-til-Excel]].

---

👉 With this method you avoid the GET limit, and you can download large results in a tidy way.  
