# limit m,n    
LIMIT后的第一个参数是输出记录的初始位置     
第二个参数偏移量，偏移多少，输出的条目就是多少    
## 例如      
ids表格仅含有id一个field      
      ```id     
      ---     
     1    
     2    
     3    
     4     
     5    
     ...    
     ...     
     197     
     198     
     199    
     200```
    
     select * from ids limit 10,1
     输出：
       id
       ---
       11
     