# Pagination to the SQL Query 

# Ada 2 contoh query paginaton
### 1. OFFSET dan FETCH

Minimal version : SQL Server 2012

Example:
> SELECT
> 	product_name,
> 	list_price
> FROM
> 	production.products
> ORDER BY
> 	list_price,
> 	product_name 
> OFFSET 10 ROWS 
> FETCH NEXT 10 ROWS ONLY;


	
**OFFSET**: Menentukan jumlah rows untuk di lewati/skip. Mandatory
**FETCH**: Menentukan jumlah rows yang akan di tampilkan. Optional
**FIRST** dan **NEXT** masing-masing adalah sinonim sehingga dapat digunakan secara bergantian. 

Cara hitung OFFSET

**PageSize * (PageNumber-1)**

## 2. ROW_NUMBER()

Example:

> WITH Agrements AS
> (
> 	SELECT		ROW_NUMBER() OVER(ORDER BY ApplicationID) AS RowNumber,
> 				BranchID,
> 				ApplicationID,
> 				AgreementNo,
> 				ContractStatus,
> 				NTF  
> 	FROM		BFIDB.dbo.Agreement 
> )
> SELECT	RowNumber,
> 		BranchID,
> 		ApplicationID,
> 		AgreementNo,
> 		ContractStatus,
> 		NTF 
> FROM	Agrements
> WHERE	RowNumber >= @Offset  AND RowNumber <= @Limit

	
Cara hitung @Offset

**PageSize** * **(PageNumber-1)+1**

Cara hitung @Limit

**(PageSize*****PageNumber)**

Example :

PageSize = 10

PageNumber = 1
	
@Offset = 1

@Limit = 10
	
" WHERE	RowNumber >= 1  AND RowNumber <= 10 "
	
	

	

