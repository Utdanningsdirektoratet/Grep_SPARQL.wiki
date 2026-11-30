> For Norwegian, see [[Overskriftsrader og UTF-8 ved import av CSV til Excel|Overskriftsrader-og-utf-8-ved-import-av-SCV-til-Excel]]

# Header rows and UTF-8 when importing CSV into Excel  

When you download results from the Workbench as CSV and open them in Excel, two things often cause trouble:  

1. **The header row** – The first row always contains the variable names from the SPARQL query. But in Excel (especially the first time on a new PC or a new Office installation), the option *"Use First Row as Headers"* is usually **not ticked**. Row 1 is then interpreted as ordinary data instead of column names.  
2. **The UTF-8 character set** – The result file is saved as UTF-8, but Excel with Norwegian default settings often expects ANSI/Latin1. This can turn æ, ø and å into strange symbols.  

---

## How to import CSV correctly into Excel

1. **Open from the menu, do not double-click**  
   - Go to *Data → Get Data → From Text/CSV*.  
   - Choose the file you have downloaded.  

2. **Choose the character set (UTF-8)**  
   - In the import window: choose *File Origin → 65001: Unicode (UTF-8)*.  
   - æ, ø, å and the Northern Sámi special characters are then displayed correctly.  

3. **Take care of the header row**  
   - Tick *Use First Row as Headers* if you want the variable names to become column names in Excel.  
   - If you do not, the variable names appear as ordinary data in row 1.  

4. **Confirm and load**  
   - Click *Load*, and you now have a correct Excel sheet with both the character set and the column names in place.  

---

## What does the problem look like in practice?

- **Without UTF-8**:  
  Column names and values can get strange symbols such as `Ã¸` instead of `ø`.  

- **Without a header row**:  
  The variable names (`lpKode`, `tittel`, `status`, …) appear in the first row instead of as column headings.  

---

👉 With this method you get both the right character set and the headings in place every time you import SPARQL results into Excel.  
