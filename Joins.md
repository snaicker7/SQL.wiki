<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-US style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>



Inner joins | Left Outer joins | Right outer join
-- | -- | --
  |   |  
For every student   For   every batch   If   join condition    Is   met   Add   to result | For row in a    For   row in b   If   condition is met    Add   to result   +   add all the rows from left | For row in a    For   row in b   If   condition is met    Add   to result   +   add all the rows from right
Combines the rows   where both matches the condition |   |  
  |   |  
Time complexity:-   n*m |   |  
  |   |  
Batch 1 from   students will check for all the batch id in the batch table, even if it finds   a match |   |  
It always works   when a condition is matched by may not work if in case the condition has an   id and that id is null, for such cases inner join doesn’t show the null id   record |   |  



</div>

<!--EndFragment-->
</body>

</html>
