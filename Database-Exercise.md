# limit m,n & limit m offset n
**LIMIT后的第一个参数是输出记录的初始位置**    
**第二个参数偏移量，偏移多少，输出的条目就是多少**   
## limit m,n       
ids表格仅含有id一个field
            
     id  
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
     200
    
     SELECT * FROM ids LIMIT 10,1
     输出：
       id
       ---
       11

     
     SELECT * FROM ids LIMIT 10,3
     输出：
       id
       ---
       11
       12
       13
## limit m,offset n      
与limit m,n最大的区别是前后两个参数的位置颠倒了一下             
      SELECT * FROM ids LIMIT 10,OFFSET 2                                       
       输出：                
       id             
       ---              
       3             
       4            
       5             
       6            
       7        
       8             
       9       
       10      
       11          
       12```